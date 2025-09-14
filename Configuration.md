# ⚙️ Configuration

## Locating the config file

> [!NOTE]
> Paper has an optional flag to change the plugin root directory, so the location may differ.

The `config.yml` file is located within the plugins' data directory.

For most server operators, this will be `<serverRoot>/plugins/EzChestShopReborn`.

## Language

The language used by the plugin can be configured through the `language` config option.

> [!NOTE]
> The default language is English.

> [!TIP]
> You can add custom language files to the `<serverRoot>/plugins/EzChestShopReborn/translations` directory.
>
> Use the [English translation file](https://github.com/nouish/EzChestShop/blob/main/core/src/main/resources/translations/Locale_EN.yml) as a starting point.

> [!CAUTION]
> All translations are provided by other users.
>
> Some translatiotions may be wrong or completely missing. In the event of missing translations, the default English translation will be used instead.

| Option      | Name            | Link to latest version
| ----------- | --------------- | ------------ 
| `Locale_CN` | Chinese         | [translations/Locale_CN.yml](https://github.com/nouish/EzChestShop/blob/main/core/src/main/resources/translations/Locale_CN.yml)
| `Locale_DE` | German          | [translations/Locale_DE.yml](https://github.com/nouish/EzChestShop/blob/main/core/src/main/resources/translations/Locale_DE.yml)
| `Locale_EN` | English         | [translations/Locale_EN.yml](https://github.com/nouish/EzChestShop/blob/main/core/src/main/resources/translations/Locale_EN.yml)
| `Locale_ES` | Spanish         | [translations/Locale_ES.yml](https://github.com/nouish/EzChestShop/blob/main/core/src/main/resources/translations/Locale_ES.yml)
| `Locale_FA` | Persian (Farsi) | [translations/Locale_FA.yml](https://github.com/nouish/EzChestShop/blob/main/core/src/main/resources/translations/Locale_FA.yml)
| `Locale_FR` | French          | [translations/Locale_FR.yml](https://github.com/nouish/EzChestShop/blob/main/core/src/main/resources/translations/Locale_FR.yml)
| `Locale_PL` | Polish          | [translations/Locale_PL.yml](https://github.com/nouish/EzChestShop/blob/main/core/src/main/resources/translations/Locale_PL.yml)
| `Locale_RU` | Russian         | [translations/Locale_RU.yml](https://github.com/nouish/EzChestShop/blob/main/core/src/main/resources/translations/Locale_RU.yml)
| `Locale_SK` | Slovakian       | [translations/Locale_SK.yml](https://github.com/nouish/EzChestShop/blob/main/core/src/main/resources/translations/Locale_SK.yml)
| `Locale_TR` | Turkish         | [translations/Locale_TR.yml](https://github.com/nouish/EzChestShop/blob/main/core/src/main/resources/translations/Locale_TR.yml)
| `Locale_UA` | Ukrainian       | [translations/Locale_UA.yml](https://github.com/nouish/EzChestShop/blob/main/core/src/main/resources/translations/Locale_UA.yml)
| `Locale_VI` | Vietnamese      | [translations/Locale_VI.yml](https://github.com/nouish/EzChestShop/blob/main/core/src/main/resources/translations/Locale_VI.yml)


## Database

The database engine can be changed using the `database.type` config option.

Note that extra configuration is required for MySQL to connect to the remote server.

> [!NOTE]
> A local SQLite database will be used by default.

> [!WARNING]
> The MySQL implementation is **not** recommended, because it has known issues that we currently have no plans to fix.

The two supported database engines are:
* `SQLite` (local)
* `MySQL` (remote)

## Options

> [!CAUTION]
> This section has not been written yet :-/
