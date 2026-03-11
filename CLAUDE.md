# CLAUDE.md — AI Assistant Guide for ACL-Aid-Z

## Project Overview

**ACL-Aid-Z** is a self-contained Java library implementing Relationship-Based Access Control (ReBAC) in the style of Google's [Zanzibar](https://research.google/pubs/pub48190/) authorization system. It allows developers to define object types and relations, store relationship tuples, and evaluate access checks with composable rewrite rules (union, intersection, exclusion, computed userset, tuple-to-userset).

- **Language:** Java 11
- **Build Tool:** Maven
- **Test Framework:** JUnit 4
- **License:** Apache 2.0
- **Group / Artifact:** `com.strategicgains` / `acl-aid-z`
- **Current Version:** `1.0-SNAPSHOT`
- **No production dependencies** — the library is fully self-contained

---

## Repository Layout

```
ACL-Aid-Z/
├── pom.xml                              # Maven build config (Java 11, plugins, GPG signing)
├── README.md                            # User-facing documentation and quick-start
├── AGENTS.md                            # Contributor guidelines (style, commands, PR rules)
├── CLAUDE.md                            # This file — AI assistant guide
├── docs/
│   └── images/
│       ├── ACL-Aid-namespace.png        # Visual diagram of namespace structure
│       └── ACL-Aid-namespace.txt        # Text-form reference for namespace format
└── src/
    ├── main/java/com/strategicgains/aclaid/
    │   ├── AccessControl.java           # Main entry point (namespace equivalent)
    │   ├── annotation/
    │   │   └── RequiresRelation.java    # Metadata annotation for relation validation
    │   ├── builder/
    │   │   ├── AccessControlBuilder.java    # Fluent API root builder
    │   │   ├── ObjectDefinitionBuilder.java # DSL for defining object types
    │   │   ├── RelationBuilder.java         # DSL for configuring relations
    │   │   ├── TupleBuilder.java            # DSL for adding tuples
    │   │   └── rewrite/
    │   │       ├── Rewrites.java            # Static factory methods (union, _this, etc.)
    │   │       ├── UnionBuilder.java
    │   │       ├── IntersectionBuilder.java
    │   │       ├── ExclusionBuilder.java
    │   │       ├── ComputedUserSetBuilder.java
    │   │       └── TupleToUserSetBuilder.java
    │   ├── domain/
    │   │   ├── ObjectId.java            # Qualified resource identifier (namespace:type/id)
    │   │   ├── UserSet.java             # Userset representation (object#relation)
    │   │   ├── Tuple.java               # Access control tuple (userset, relation, objectId)
    │   │   ├── TupleStore.java          # Storage interface (pluggable)
    │   │   ├── SimpleTupleStore.java    # In-memory HashMap-based implementation
    │   │   ├── ObjectDefinition.java    # Object type definition (relations + check logic)
    │   │   ├── RelationDefinition.java  # Relation configuration with optional rewrite rules
    │   │   ├── ObjectPath.java          # Path traversal helper
    │   │   ├── TupleSet.java            # Set of tuples
    │   │   └── rewrite/
    │   │       ├── RewriteRule.java     # Interface for all rewrite rules
    │   │       ├── This.java            # Direct membership (leaf rule)
    │   │       ├── Union.java           # Logical union of rules
    │   │       ├── Intersection.java    # Logical intersection of rules
    │   │       ├── Exclusion.java       # Logical exclusion (set difference)
    │   │       ├── ComputedUserSet.java # Redirect to another relation on same object
    │   │       ├── TupleToUserSet.java  # Follow a relation pointer to another userset
    │   │       └── expression/
    │   │           ├── (5 expression evaluator files)
    │   └── exception/
    │       └── InvalidTupleException.java   # Thrown on invalid tuple construction
    └── test/java/com/strategicgains/aclaid/
        ├── AccessControlTest.java       # Core access control behavior tests
        ├── RewriteRuleTest.java         # Rewrite rule combination tests
        ├── ZanzibarAcademyTest.java     # Zanzibar algorithm examples (good reference)
        ├── CartaExampleTest.java        # Real-world usage patterns
        ├── ObjectIdTest.java
        ├── ObjectPathTest.java
        ├── QualifiedResourceNameTest.java
        └── SimpleTupleStoreTest.java
```

---

## Core Concepts

### Data Formats

| Format | Example | Description |
|--------|---------|-------------|
| Object ID | `app:doc/roadmap` | `namespace:type/id` — identifies a resource |
| User | `app:user/kim` | Same format, but of a user type |
| Userset | `app:group/admins#member` | `object#relation` — set of users via relation |
| Wildcard | `app:user/*` | Wildcard user (valid in tuples) |
| Tuple | `app:user/kim#owner@app:doc/roadmap` | Full ACL record |

### Key Classes

- **`AccessControl`** — the runtime; holds object definitions and a `TupleStore`. Call `check(userset, relation, objectId)` to evaluate authorization.
- **`AccessControlBuilder`** — fluent DSL for configuring `AccessControl`. Start here.
- **`TupleStore`** / **`SimpleTupleStore`** — interface + in-memory implementation. Implement `TupleStore` to plug in a real database.
- **`RewriteRule`** — interface for composable authorization logic (`This`, `Union`, `Intersection`, `Exclusion`, `ComputedUserSet`, `TupleToUserSet`).

### Rewrite Rules (via `Rewrites` static factory)

```java
import static com.strategicgains.aclaid.builder.rewrite.Rewrites.*;

_this()                          // Direct tuple membership (leaf rule)
computedUserSet("owner")         // Redirect: check the "owner" relation on the same object
tupleToUserSet("parent", "viewer") // Follow "parent" tuples, check "viewer" on those objects
union(_this(), computedUserSet("owner"))        // OR: any rule matches
intersection(_this(), computedUserSet("admin")) // AND: all rules must match
exclusion(_this(), computedUserSet("banned"))   // this() MINUS computedUserSet("banned")
```

---

## Build & Development Commands

```bash
# Run all tests
mvn test

# Run a specific test class
mvn -Dtest=ZanzibarAcademyTest test

# Build JAR (skipping tests)
mvn -DskipTests package

# Full verify: tests + attach sources/javadocs + GPG signing
mvn verify

# Install to local Maven repository
mvn install
```

> **Note:** `mvn verify` triggers GPG signing via `maven-gpg-plugin`. Ensure a local GPG key is configured before running this in a publishing context.

Build output goes to `target/`. Never commit files from `target/`.

---

## Coding Style Conventions

Follow these conventions when modifying or adding code:

- **Java version:** 11 (language features and APIs must be compatible with Java 11)
- **Indentation:** tabs (not spaces)
- **Brace style:** Allman — opening braces on a new line
- **Class names:** `UpperCamelCase`
- **Method and variable names:** `lowerCamelCase`
- **Package root:** `com.strategicgains.aclaid`
- **JavaDoc:** preferred on public APIs; doclint is disabled in the build so missing tags do not break the build
- **No formatter or linter is enforced** — maintain consistency with surrounding code

Example of correct brace style:

```java
public boolean check(UserSet userset, String relation, ObjectId objectId)
{
    ObjectDefinition objectDefinition = objectsByName.get(objectId.getType());
    if (objectDefinition == null) return false;
    return objectDefinition.check(tuples, userset, relation, objectId);
}
```

---

## Testing Guidelines

- All tests use **JUnit 4** (`org.junit.*`). Do not use JUnit 5.
- Test files are named `*Test.java` and live under `src/test/java/com/strategicgains/aclaid/`.
- Each test class corresponds to a specific domain class or scenario.
- `ZanzibarAcademyTest.java` and `CartaExampleTest.java` serve as living documentation of usage patterns — consult them when writing new features.
- When adding a new class, add a matching `ClassNameTest.java` in the test tree.
- Run focused tests with: `mvn -Dtest=ClassNameTest test`

---

## Git Workflow

- **Main branch:** `master`
- **Feature branches:** Use descriptive names; AI-generated branches follow `claude/<description>-<id>` convention.
- **Commit messages:** Short, imperative sentences, no prefix tags (e.g., `Added throws InvalidTupleException`, not `feat: add throws`).
- Push with: `git push -u origin <branch-name>`

---

## Common Patterns & Gotchas

1. **Wildcard users are valid; wildcard resources are not.** Using `app:user/*` as the userset in a tuple is supported. Using a wildcard in the object ID portion raises `InvalidTupleException`.

2. **Relations must be registered before adding tuples.** `AccessControl.addTuple()` validates that the relation exists in an object definition. Define schema before data.

3. **`AccessControl` is the "namespace" in Zanzibar terms.** A single `AccessControl` instance manages all object types and their tuples for a given namespace.

4. **`TupleStore` is pluggable.** `SimpleTupleStore` is an in-memory implementation suitable for tests and prototyping. For production, implement `TupleStore` backed by a real datastore.

5. **`check()` returns `false` (not an exception) for unknown object types.** Undefined objects silently deny access.

6. **Builder is separate from runtime.** Use `AccessControlBuilder` to configure, then call `.build()` to get an `AccessControl` instance. The builder and runtime are separate objects.

7. **`ParseException` on string-form inputs.** The `check(String, String, String)` and `addTuple(String, String, String)` overloads parse format strings and may throw `ParseException` if malformed.

---

## Architecture Notes

- The library performs **pure in-memory computation** — no I/O during `check()` calls (assuming in-memory `TupleStore`).
- Authorization evaluation follows the Zanzibar model: `check()` converts requests to boolean expressions and recursively evaluates userset rewrite rules.
- The design is intentionally **stateless at evaluation time** — `AccessControl` holds state (tuples + definitions), but `check()` is a pure read operation.
- There are **no external runtime dependencies**. JUnit 4 is test-scope only.

---

## What to Avoid

- Do not add production dependencies without strong justification — the zero-dependency design is intentional.
- Do not use JUnit 5 or Hamcrest matchers; keep tests on JUnit 4 assertions.
- Do not commit `target/` artifacts.
- Do not use Java features beyond Java 11 compatibility.
- Do not skip `mvn test` before committing; all tests must pass.
