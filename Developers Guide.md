# Developer's Guide

This plugin uses internal Minecraft code ("NMS"), and is not very beginner-friendly.

Some prior experience with Java development is necessary to proceed to build this plugin, though you should be able to do so by [following the steps performed by GitHub Actions](https://github.com/nouish/EzChestShop/blob/main/.github/workflows/main.yml).

## Requirements

* Java 21 or later
* Apache Maven
* Spigot builds from BuildTools for the versions supported in the EzChestShopReborn version you are attempting to build.


## Build with Maven

> [!TIP]
> Check out the GitHub Actions [workflow config](https://github.com/nouish/EzChestShop/blob/main/.github/workflows/main.yml) for a functional example of setting up and building the plugin :)

With the requirements in place, use the following command to build EzChestShopReborn:

```bash
mvn clean package
```

## Contributing

> [!TIP]
> Join us on Discord and discuss changes before you spend a lot of time making a PR that might not be wanted.

Feel free to submit pull requests :)

Please try to keep individual PRs as short and readable as possible. Open multiple PRs if necessary to avoid bundling unrelated changes.

Changes should follow the same coding style as the existing project. The use of `var` is acceptable, but should not be used if the type is not obvious.

> [!NOTE]
> At present, the plugin is being stripped of features that very few servers use, in order to make it easier to maintain over time.
> 
> There are plans to completely replace the EzChestShopReborn plugin with a new and reimagined plugin in the future under a different name. This will separate us from the legacy EzChestShop plugin completely, and will no longer depend on Minecraft internals to function.
> 
> There is no ETA on when this will happen.
