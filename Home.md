# Welcome to the Wiki!

This describes the L-CAS deployment infrastructure, build around [AptLy](https://www.aptly.info/), [GitHub Actions](https://github.com/features/actions), [self-hosted GitHub Action Runners](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners), a dockerised [Git-buildpackage](https://manpages.debian.org/testing/git-buildpackage/gbp-buildpackage.1.en.html) pipeline that utilised off-the-shelf OSRF technologies used for ROS2 (adopting the best pieces of  
[ros-buildfarm](https://github.com/ros-infrastructure/ros_buildfarm).

## AptLy Repository structure and provision

Our aptly server is at https://lcas.lincoln.ac.uk/apt/.

Planned Repository structure:
* `/lcas` prefix for the main public repository (aptly key: `lcas_ros`)
* `/restricted/XXX` prefix for any packages that are generally restricted, accessibly via HTTPS only with HttpBasicAuth for different sub tenants (`XXX`), e.g. `aoc`, (aptly key: `lcas_restricted_XXX`)
* `/api` API endpoint (authenticated with HttpBasicAuth
* `/staging` prefix for the staging repository used for the build process to stage packages. Access should be restricted to the build processes itself. Again authenticated via HttpBasicAuth and secured by HTTPS only (aptly key: `lcas_stage`)

The current repository structure is here:
![aptly structure](https://lcas.lincoln.ac.uk/apt/aptly_graph.png)


Other endpoints are possible if and when needed. Authentication and https envelop implemented on main Reverse Proxy Server, not aptly itself. Generally, we only provide Debian packages for the main Ubuntu distribution and ROS2 distribution pair, e.g. `humble` on `jammy`. Default architecture is amd64, but support for arm64 is provided. 

## ROSDistro

The main configuration of our distribution remains at https://github.com/LCAS/rosdistro. Usage instructions for developers and end-users is also provided there for the whole L-CAS distribution

## GitHub Integration

https://github.com/LCAS/docker-dpkg-build/ provides the dockerised Builder action, that can be dispatched to build a specific package. It heavily relies on GitHub action to serve as the main principle to run build jobs and trigger them. Any secrets required (access tokens) are managed through the GitHub Action secret mechanism and are never part of the repository itself. By default, actions run on our own on-premise infrastructure (`lcas` runner group).
