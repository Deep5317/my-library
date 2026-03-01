---

# Maven Central Deployment Documentation

## 1. Objective

The objective of this task was to create a Java library using Maven and publish it to the Maven Central Repository by completing all required validation, signing, and release procedures through the Sonatype Central Portal.

The artifact was published under:

```text
io.github.Deep5317:my-library:1.0.0
```

The source code is hosted on GitHub and the artifact is publicly available on Maven Central Repository, managed by Sonatype.

---

## 2. Sonatype Central Onboarding (Going Live)

Before deployment, onboarding with Sonatype Central was required.

### Step 2.1: Account Creation

* Created an account on the Sonatype Central Portal.
* Verified email and completed profile setup.

### Step 2.2: Namespace Ownership Verification

Since the groupId used was:

```
io.github.Deep5317
```

Sonatype required proof of ownership of this namespace.

Verification was completed by:

* Linking the GitHub repository.
* Confirming ownership of the GitHub username.
* Allowing Sonatype to validate that the namespace matched the GitHub account.

Once approved, the namespace was authorized for publishing.

This step is mandatory before any artifact can be released publicly.

---

## 3. Project Initialization

A Maven-based Java library named **my-library** was created using the standard Maven structure:

```
my-library/
 ├── src/main/java
 ├── pom.xml
 └── target/
```

The following coordinates were defined in `pom.xml`:

* groupId: `io.github.Deep5317`
* artifactId: `my-library`
* version: `1.0.0`
* packaging: `jar`

---

## 4. Required Maven Central Metadata Configuration

To meet repository requirements, the following mandatory metadata was configured in `pom.xml`:

* Project name
* Description
* Project URL
* License information
* Developer details
* SCM information pointing to GitHub

This metadata is validated by Sonatype during the publishing process.

---

## 5. GPG Signing Configuration

Maven Central requires all artifacts to be cryptographically signed.

The `maven-gpg-plugin` was configured to sign artifacts during the `verify` phase of the Maven lifecycle.

Artifacts signed included:

* Primary JAR file
* Source JAR
* Javadoc JAR
* Corresponding `.asc` signature files

This ensures artifact integrity and authenticity.

---

## 6. Source and Javadoc Artifact Generation

The following plugins were configured:

* `maven-source-plugin` for generating `-sources.jar`
* `maven-javadoc-plugin` for generating `-javadoc.jar`

These artifacts are mandatory for Maven Central publication.

---

## 7. Central Publishing Plugin Configuration

The following plugin was configured:

```
org.sonatype.central:central-publishing-maven-plugin
```

This plugin handled:

* Uploading artifacts to Sonatype Central
* Performing validation checks
* Managing release workflow
* Final publishing to Maven Central

Maven credentials were configured in the local `settings.xml` file under:

```
<id>central</id>
```

This resolved the initial authentication issue encountered during deployment.

---

## 8. Build and Deployment Process

Deployment was executed using:

```
mvn clean deploy
```

This triggered the following lifecycle steps:

1. Clean previous build
2. Compile source code
3. Package JAR
4. Generate source and Javadoc artifacts
5. Sign artifacts
6. Upload to Sonatype Central
7. Perform automated validation
8. Stage and release artifact

---

## 9. Sonatype Validation and Release Process

After uploading:

1. Sonatype performed automated checks:

   * Metadata validation
   * Signature verification
   * Namespace ownership validation
2. The artifact was staged.
3. Upon successful validation, it was released.
4. The artifact was synced to Maven Central.

This process officially made the library live and publicly searchable.

---

## 10. Final Result

The my-library artifact was successfully:

* Onboarded and verified through Sonatype Central
* Signed using GPG
* Validated and staged
* Released to Maven Central
* Made publicly available under `io.github.Deep5317`

---

If needed, I can now prepare:

* A short interview-ready explanation of the full Sonatype release process
* A version 1.0.1 release documentation update
* Or a detailed technical report format suitable for academic submission
