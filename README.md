# SSL10n

for game BeatSaber. This is for modder. For other part, refer to [this](https://github.com/frto027/ssl10n.csv/tree/master).

a **backend** library for Simple Stupid Localization

All mods share the same key pool, so prefix your key with something like your mod id.

## version matrix

The lib is designed to be a global library. But you need a version number for mod compat.

 beatsaber-hook version | sslocalization ver | comment
---|---|---
N/A | N/A | game 1.37.0, not released
N/A | N/A | game 1.40.4, not released
N/A | N/A | game 1.40.5, not released
N/A | N/A | game 1.40.6, not released
N/A | N/A | game 1.40.7, not released
6.\*.\* | ^0.7.0 | bshook 6.4.1, game 1.40.8
9.\*.\* | ^0.16.0| bshook 9.4.3, game 1.45.3
10.\*.\* | ^0.17.2| bshook 10.0.0, game 1.47.0


add this library to your `qpm.json` and rerun `qpm restore`. make sure you're using a proper version.

```json
    {
      "id": "sslocalization",
      "versionRange": "^0.7.0",
      "additionalData": {}
    }
```

# Usage(basic, with csv file)

add a `localize.csv` in your mod with the following content, add more keys in this file. (see [csv.md](/docs/csv.md) for more details, [mod example](https://github.com/BeatSaberCN/Loqolizer/blob/master/localize.csv)):

> [!TIP]
> you see the csv in example mod has a row `csv2hpp_config_key_start=LOQOLIZER_`. It's optional but tells the csv2hpp script check and remove prefix in generated function names.

```csv
LANGUAGE_EN,description,English,French,Spanish,German,Italian,Portuguese (Brazil),Portuguese,Russian,Greek,Turkish,Danish,Norwegian,Swedish,Dutch,Polish,Finnish,Japanese,Simplified Chinese,Traditional Chinese,Korean,Czech,Hungarian,Romanian,Thai,Bulgarian,Hebrew,Arabic,Bosnian
Polyglot,(don't delete this line),(anything before this line will be parsed as csv but ignored),,,,,,,,,,,,,,,,,,,,,,,,,,,
```

add this to your `CMakeLists.txt`, this convert the csv file to cpp source at build time so you can load and use them directly in source file.

```cmake
include(${EXTERN_DIR}/includes/sslocalization/shared/utils/csv2hpp.cmake)
# argument: projectname, generated_build_folder, include_header_name, your_csv_file_path1, your_csv_file_path2, your_csv_file_path3, ...
ssl10n_csv2hpp(${COMPILE_ID} ${CMAKE_CURRENT_BINARY_DIR}/SSL10nGenerated SSL10nGenerated.hpp "${CMAKE_CURRENT_SOURCE_DIR}/localize.csv")
```

and use this in your mod

```cpp
#include "SSL10nGenerated.hpp"

void late_load(){
    SSL10nGen::LoadCsv();
}

void somewhere_else(){
    std::string str1 = SSL10nGen::STR::YOUR_STR();

    // See https://fmt.dev/ for more format details
    std::string formatted_str = SSL10nGen::FMT::YOUR_FORMAT_STR("format arg1", "format arg2");
}

```

Don't forget make a pull request to [ssl10n.csv's mod list](https://github.com/frto027/ssl10n.csv/blob/master/src/mods.ts) so your mod will be translated by the community!

# Usage(advanced, with api)

In this way, you don't need update your `CMakeLists.txt`. However, you need feed key/values by your self, and handle csv file manually (as asset or something else) if exists.

See [SSL10n.hpp](/shared/include/SSL10n.hpp) for more api.

```cpp
#include "SSL10n.hpp"
#include "SSL10n/GameKeys.hpp"

void late_load(){

    //////////////////////////////////////////////////////////////////
    // ------------------ add your key-value database --------------//
    //////////////////////////////////////////////////////////////////

    // You need some way to tell the library about your key-values for each languages
    // If you want parse a csv file, use `SSL10n::Database::PolyhglotFormat`
    // Compat with polyglotunity's format. https://github.com/agens-no/PolyglotUnity
    // Clone the [master sheet] of the following link and export csv file.
    // https://docs.google.com/spreadsheets/d/17f0dQawb-s_Fd7DHgmVvJoEGDMH_yoSd8EYigrb0zmM/
    SSL10n::Database::PolyglotFormat::AddCSVFile("/sdcard/your_mod_asset.csv");
    SSL10n::Database::PolyglotFormat::AddCSVContent(text, sizeof(text));
    // If you want add some key-value directly
    SSL10n::Database::AddKeyValue("MYMOD_KEY", "en_value"); // for english
    SSL10n::Database::AddKeyValue("MYMOD_KEY", "sc_value", SSL10n::L_Simplified_Chinese);
    SSL10n::Database::Helper()
        .v("MY_FORMAT_KEY", "answer is {}")
        .v("MYMOD_key1","en_value1")
        .v("MYMOD_key2","en_value2")
        .v("MYMOD_key3","en_value3");
    SSL10n::Database::Helper(SSL10n::L_Simplified_Chinese)
        .v("MYMOD_key1","sc_value1")
        .v("MYMOD_key2","sc_value2")
        .v("MYMOD_key3","sc_value3");

    ///////////////////////////////////////////////////////////////
    // ------------------- use key-values -----------------------//
    ///////////////////////////////////////////////////////////////

    // To get the result of current language, just use SSL10n::Get
    std::string result = SSL10n::Get("MYMOD_key1");
    // See https://fmt.dev/ for more format details
    std::string result2 = SSL10n::FormatKey("MY_FORMAT_KEY", 42);
    // You can use a default fmt value to provide an IDE check and compile-time error detect
    std::string result3 = SSL10n::FormatKeyWithDefault("MY_FORMAT_KEY", "the awnswer is {}", 42);
    /*
        The mod also feed values from the game's polyglot system, so you can access the game's i18n
        texts. To get the result of some game keys, use the game keys directly or use SSL10n::GameKeys.
    */
    std::string result_game_key = SSL10n::Get(SSL10n::GameKeys::LANGUAGE_THIS_EN);


    //////////////////////////////////////////////////////////////
    //------------------ handle language change ----------------//
    //////////////////////////////////////////////////////////////

    /* 
        Not required.
        The game re-creates most of UIs automatically when switch language.
    */
    SSL10n::OnLanguageChangeCallback.addCallback([](){
        std::string result = SSL10n::Get("MYMOD_key1");
        some_log(result);
    });
}
```

See [csv.md](/docs/csv.md).

## Qmod build

- build `qpm s build`
- debug `qpm s copy`
- release `qpm qmod zip`. no release, this is a library

## Tests

There's a test folder, maybe outdated sometimes. In there you can compile an executable that uses the lib source without android ndk.

## About the Language Controller Mod

This library/mod doesn't have UI, what it does is just ~~follows game language~~ stay in english.

Another language controller mod can be made to control the mod language, or setup some preference like language fallback behaviors.

Designed to be work with [Loqolizer](https://github.com/BeatSaberCN/Loqolizer/tree/master).

~~Naturally works with [PolyglotInject](https://github.com/qe201020335/PolyglotInject).~~

See namespace `SSL10n::LanguageController` in `SSL10n.hpp`
## Q&A

**Why use `csv` to store key values?**

Not only key-values, but also key **descriptions** for translator. We use Polyglot's csv format because it's simple and stupid. 

We don't have a standard json format for translate. The csv format encorage you write descriptions for your keys.

**What's `csv2hpp`? Should I use it?**

This is a python script that help you convert csv file to source code. With this script you don't need handle the csv assets by your self.

This script is not required, if your mod already have asset support and want load your csv by your self. No need change your `CMakeLists.txt`. See advanced usage for csv file loading.

**Can I use other format like `json`?**

Yes, you can load any keys in your mods. So you can read your json file by your self and load them. See advanced usage for key values loading.

But don't forget that `ssl10n.csv` need your csv file to feed the crowdin project, so the translators are able to translate your mods.

Of cource we can let `ssl10n.csv` read your json. Let me know your json format if you really like json format.

**Related project?**

**sslocalization** This library, avaliable in qpm package. Provide a key-value pool for all mods.

**ssl10n.csv** Collect `csv` files from every mods. Send them to a crowdin project. Generate a website that provide translated texts.

**Loqolizer** Load translated texts to the game.

## Credits

* [zoller27osu](https://github.com/zoller27osu), [Sc2ad](https://github.com/Sc2ad) and [jakibaki](https://github.com/jakibaki) - [beatsaber-hook](https://github.com/sc2ad/beatsaber-hook)
* [raftario](https://github.com/raftario)
* [Lauriethefish](https://github.com/Lauriethefish), [danrouse](https://github.com/danrouse) and [Bobby Shmurner](https://github.com/BobbyShmurner) for [template](https://github.com/Lauriethefish/quest-mod-template)
* Metalit for new [mod template](https://github.com/Metalit/quest-mod-template)
