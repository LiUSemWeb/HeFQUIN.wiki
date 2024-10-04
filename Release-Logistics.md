# Release Logistics

General development work is performed on feature branches, which are merged in to the `main` branch using pull requests (PRs). All feature branches should update `CHANGELOG.md` (see details below)  to ensure release documentation is accurate and complete.

## Preparing for a new release
When preparing for a new release, follow the steps below. All release branches should follow the pattern `release/major.minor.patch` and are **feature frozen** — only minor bug fixes are allowed.

1. Merge all PRs that should be part of the new release. Ensure that no critical features are left out.
2. Create and switch to a new release branch, following the naming convention `release/<version>`:
```bash
git checkout -b release/v1.0.0
git push --set-upstream origin release/v1.0.0
```
3. Update the version number on the release branch:
```bash
mvn versions:set -DnewVersion=1.0.0 -DgenerateBackupPoms=false
git add **/pom.xml
git commit -m "bump up version to v1.0.0"
git push
```
4. Review and update `CHANGELOG.md` in the root directory based on the merged PRs since the last release. Note that the changelogs are intended for humans, not machines, and the same types of changes should be grouped. Changes should be grouped by type (e.g., Added, Changed, Fixed), using the [Keep a Changelog](http://keepachangelog.com/) format. Example:
```markdown
# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and
this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [unreleased]
### Added
- Support for operator y.

## [v1.0.0] - 2024-10-03

### Changed
- Refactored the query optimization algorithm.
```
5. Tag and push the release branch to GitHub:
```bash
git tag -a v1.0.0 -m "Release version v1.0.0"
git push origin v1.0.0
```
6. In the GitHub UI, open a PR for the release branch and ensure that it is merged into `main`.
7. Pull the latest changes from `main` and prepare the binaries:
```bash
git checkout main
git pull 
mvn clean package && mvn package -pl hefquin-service -P build-war -am
```
8. Prepare the distribution (`dist/`) folder:
```bash
mkdir -p ./dist/libs
cp ./hefquin-cli/target/hefquin-cli-1.0.0.jar ./dist/libs
cp -r ./bin ./dist && cp -r ./bat ./dist
zip -r dist.zip ./dist
```
9. In the GitHub UI, go to the `Releases` section and click `Draft a new release`. Use the version number as the release title (e.g., v1.0.0) and include the relevant parts of the changelog as the release notes. Attach the following binaries: `hefquin-service/target/hefquin-service-1.0.0.war` and `dist.zip`.
10. Increase the version number beyond the version of the release.
```bash
git checkout -b snapshot/v1.0.1-SNAPSHOT
mvn versions:set -DnewVersion=1.0.1-SNAPSHOT -DgenerateBackupPoms=false
git add **/pom.xml
git commit -m "bump up version beyond v1.0.0"
git push --set-upstream origin snapshot/v1.0.1-SNAPSHOT
```
11. In the GitHub UI, open a PR for the snapshot-version branch and ensure that it is merged into `main`.

##  Docker Image and Maven Library Publishing
To enhance the integration and deployment processes, both a Maven library and a Docker image are automatically built and published with each new release. The corresponding GitHub Actions are specified in ??? (for the Maven libraries) and in [.github/workflows/docker.yml](https://github.com/LiUSemWeb/HeFQUIN/blob/main/.github/workflows/docker.yml) (for the Docker images).

### Docker image
The Docker images are hosted on GitHub Container Registry (`ghcr.io`), making it easy to pull the latest version. For example:
```bash
docker pull ghcr.io/liusemweb/hefquin:latest
```

### Maven library
The Maven libraries are hosted on GitHub Packages at `https://maven.pkg.github.com/LiUSemWeb/HeFQUIN`. To use these libraries in your Maven project, include the following configuration in your `pom.xml`:

```xml
<repositories>
    <repository>
        <id>github</id>
        <url>https://maven.pkg.github.com/LiUSemWeb/HeFQUIN</url>
    </repository>
</repositories>

<dependency>
    <groupId>se.liu.ida.hefquin</groupId>
    <artifactId>hefquin-engine</artifactId>
    <version>1.0.0</version>
</dependency>
```