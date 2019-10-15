# Continuous Integration

***


CI is the practice of Continuous Integration. It's a collection of practices that let development teams deliver code changes frequently and reliably. This allows developers to quickly develop small implementation changes and check them into version control more regularly.

CI establishes an automated process for building, packaging, and testing applications. This leads to a consistent integration process, which accelerates code commits, catches errors earlier, and increases software quality. Earlier software commits also increase the ability of developers to collaborate easily on code development.

***

## Source

Source for all projects is kept in GitHub. Here are links to current CI-capable projects:

* BioNames: [NCATS-Tangerine/reasoner-tools](https://github.com/NCATS-Tangerine/reasoner-tools)
* Onto: [NCATS-Tangerine/reasoner-tools](https://github.com/NCATS-Tangerine/reasoner-tools)
* TranQL: [NCATS-Tangerine/tranql](http://github.com/NCATS-Tangerine/tranql)

The README.md file in each repo contains more information on which files to edit. This is important since both BioNames and Onto live in the same repo.


***

## Build

Currently, all CI-based projects are Python-based and thus not compiled, so the build process consists of installing software dependencies and then running tests to verify the build.

The [Travis CI](https://docs.travis-ci.com/) Continuous Integration platform is used for automated builds.  Each commit to one of the GitHub repositories mentioned above starts a build which is followed by a suite of unit tests. The user is notified of the result so they may commit a fix if necessary.

The Travis build script for each project is in a (hidden) dot file called `.travis.yml`. For **TranQL**, this file is located at [NCATS-Tangerine/tranql/.travis.yml](https://github.com/NCATS-Tangerine/tranql/.travis.yml). The **BioNames** and **Onto** `.travis.yml` file is located at [NCATS-Tangerine/reasoner-tools/.travis.yml](https://github.com/NCATS-Tangerine/reasoner-tools/.travis.yml).

***


## Containers

Project containers are kept in the DockerHub registry in the renciorg organization.  There are repositories set up under the renciorg organization for each project.

Project containers are built from scripts. Build scripts for **BioNames**, **Onto**, and **TranQL** are kept in the GitHub container repository: [NCATS-Tangerine/green-compose](https://NCATS-Tangerine/green-compose).

The build command is `comp`. It is available at [NCATS-Tangerine/green-compose/bin/comp](https://github.com/NCATS-Tangerine/green-compose/bin/comp). The `comp` command is used to build a project's container, to push it to DockerHub, and can be also be used to run a container. In addition, it can also be used to build and push multiple projects at once. 

While the automated builds build on a remote server, the manual build builds a docker container in your local directory. The local container can then be run normally using Docker commands (for more information, see the `[docker run](https://docs.docker.com/engine/reference/commandline/run/)` command).

Note that the latest version of each project is always available on DockerHub. It can be downloaded and run without having to build it or download code from GitHub, again, using `docker run`.

***


## Testing

### Unit Tests

### System Tests

### Uptime Tests

## Code Coverage


## Documentation