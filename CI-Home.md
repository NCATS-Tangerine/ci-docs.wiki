# Continuous Integration

***


CI is the practice of Continuous Integration. It's a collection of practices that let development teams deliver code changes frequently and reliably. This allows developers to quickly develop small implementation changes and check them into version control more regularly.

CI establishes an automated process for building, packaging, and testing applications. This leads to a consistent integration process, which accelerates code commits, catches errors earlier, and increases software quality. Earlier software commits also increase the ability of developers to collaborate easily on code development.

***

## Source

## Build
Currently, all CI-based projects are Python-based and thus not compiled, so the build process consists of installing software dependencies and then running tests to verify the build.

The [Travis CI](https://docs.travis-ci.com/) Continuous Integration platform is used for automated builds.  Each commit to one of the GitHub repositories mentioned above starts a build which is followed by a suite of unit tests. The user is notified of the result so they may commit a fix if necessary.

The Travis build script for each project is in a (hidden) dot file called `.travis.yml`. For **TranQL**, this file is located at [NCATS-Tangerine/tranql/.travis.yml](https://github.com/NCATS-Tangerine/tranql/.travis.yml). The **BioNames** and **Onto** `.travis.yml` file is located at [NCATS-Tangerine/reasoner-tools/.travis.yml](https://github.com/NCATS-Tangerine/reasoner-tools/.travis.yml).

## Containers
Projects may also be built manually. Build scripts for **BioNames**, **Onto**, and **TranQL** are kept in the GitHub container repository: [NCATS-Tangerine/green-compose](https://NCATS-Tangerine/green-compose). 



## Testing

### Unit Tests

### System Tests

### Uptime Tests

## Code Coverage

## Documentation
