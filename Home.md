Welcome to the wiki page for Efkolia. Efkolia is a small framework I've designed, mostly for my own convenience when creating mods. The purpose of it is to be able to provide the functionality I require without me needing to rewrite it. It is abstract, and does not suffer from being bound to any specific modding environment, furthermore, it functions in any environment which supports its dependencies, and is not limited to minecraft modding.

## Getting Started

Efkolia depends on [Sonatype](https://central.sonatype.org/) to push it's builds to [Maven](https://search.maven.org/). If you would like to contribute ***and*** push your own builds, you will need to have an account in order to push to. The details on how to create such an account are not provided here.

Your `gradle.properties` file must be written as follows:
```properties
nexusUsername=
nexusPassword=
signing.keyId=
signing.password=
```

Your nexus username and password are going to be your user token. The signing ID is generated through `gpg`, and is handled locally.

Once your publishing is setup, please run `gradle uploadArchives closeAndReleaseRepository`. Once this has been done, please give maven a couple of hours to index your new package, upon which it will become visible to be searched for.