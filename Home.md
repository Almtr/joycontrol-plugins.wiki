## Table of Contents

- Sample Plugins
    - SamplePlugin
- [Test Plugins](https://github.com/Almtr/joycontrol-plugins/wiki/Test-Plugins)
    - ParingController
    - [TestControllerButtons](https://github.com/Almtr/joycontrol-plugins/wiki/Test-Plugins#testcontrollerbuttons)
    - [TestControllerSticks](https://github.com/Almtr/joycontrol-plugins/wiki/Test-Plugins#testcontrollersticks)
- [Utility Plugins](https://github.com/Almtr/joycontrol-plugins/wiki/Utility-Plugins)
    - [RepeatA](https://github.com/Almtr/joycontrol-plugins/wiki/Utility-Plugins#repeata)
    - [SimpleMacro](https://github.com/Almtr/joycontrol-plugins/wiki/Utility-Plugins#simplemacro)
- [Pokemon Sword and Shield Plugins](https://github.com/Almtr/joycontrol-plugins/wiki/Pokemon-Sword-and-Shield-Plugins)
    - TimeSkipGlitch
        - [BuyBargains](https://github.com/Almtr/joycontrol-plugins/wiki/Pokemon-Sword-and-Shield-Plugins#buybargains-plugin)
        - [GetBerries](https://github.com/Almtr/joycontrol-plugins/wiki/Pokemon-Sword-and-Shield-Plugins#getberries-plugin)
        - [GetFeathers](https://github.com/Almtr/joycontrol-plugins/wiki/Pokemon-Sword-and-Shield-Plugins#getfeathers-plugin)
        - [GetWatts](https://github.com/Almtr/joycontrol-plugins/wiki/Pokemon-Sword-and-Shield-Plugins#getwatts-plugin)
        - [TryLotoID](https://github.com/Almtr/joycontrol-plugins/wiki/Pokemon-Sword-and-Shield-Plugins#trylotoid-plugin)
    - [AutoRaid](https://github.com/Almtr/joycontrol-plugins/wiki/Pokemon-Sword-and-Shield-Plugins#autoraid-plugin)
    - [CombineHoneyAndCandy](https://github.com/Almtr/joycontrol-plugins/wiki/Pokemon-Sword-and-Shield-Plugins#combinehoneyandcandy-plugin)
    - [HatchEggs](https://github.com/Almtr/joycontrol-plugins/wiki/Pokemon-Sword-and-Shield-Plugins#hatcheggs-plugin)
    - [LoopBattleTower](https://github.com/Almtr/joycontrol-plugins/wiki/Pokemon-Sword-and-Shield-Plugins#loopbattletower-plugin)
    - [LoopTournament](https://github.com/Almtr/joycontrol-plugins/wiki/Pokemon-Sword-and-Shield-Plugins#looptournament-plugin)
    - [ReleasePokemons](https://github.com/Almtr/joycontrol-plugins/wiki/Pokemon-Sword-and-Shield-Plugins#releasepokemons-plugin)

## 目次

- サンプルプラグイン
    - サンプル（SamplePlugin）
- [テスト用プラグイン](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%86%E3%82%B9%E3%83%88%E7%94%A8%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3)
    - ペアリングテスト（ParingController）
    - [コントローラーのボタン入力テスト（TestControllerButtons）](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%86%E3%82%B9%E3%83%88%E7%94%A8%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3#%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%E3%83%BC%E3%81%AE%E3%83%9C%E3%82%BF%E3%83%B3%E5%85%A5%E5%8A%9B%E3%83%86%E3%82%B9%E3%83%88testcontrollerbuttons)
    - [コントローラーのスティック入力テスト（TestControllerSticks）](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%86%E3%82%B9%E3%83%88%E7%94%A8%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3#%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%E3%83%BC%E3%81%AE%E3%82%B9%E3%83%86%E3%82%A3%E3%83%83%E3%82%AF%E5%85%A5%E5%8A%9B%E3%83%86%E3%82%B9%E3%83%88testcontrollersticks)
- [ユーティリティプラグイン](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%A6%E3%83%BC%E3%83%86%E3%82%A3%E3%83%AA%E3%83%86%E3%82%A3%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3)
    - [Aボタン連打（RepeatA）](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%A6%E3%83%BC%E3%83%86%E3%82%A3%E3%83%AA%E3%83%86%E3%82%A3%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3#a%E3%83%9C%E3%82%BF%E3%83%B3%E9%80%A3%E6%89%93repeata)
    - [簡易マクロ（SimpleMacro）](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%A6%E3%83%BC%E3%83%86%E3%82%A3%E3%83%AA%E3%83%86%E3%82%A3%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3#%E7%B0%A1%E6%98%93%E3%83%9E%E3%82%AF%E3%83%ADsimplemacro)
- [ポケモンソード・シールドプラグイン](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%89%E3%83%BB%E3%82%B7%E3%83%BC%E3%83%AB%E3%83%89%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3)
    - 日付変更バグ（TimeSkipGlitch）
        - [ほりだしもの自動購入（BuyBargains）](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%89%E3%83%BB%E3%82%B7%E3%83%BC%E3%83%AB%E3%83%89%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3#%E3%81%BB%E3%82%8A%E3%81%A0%E3%81%97%E3%82%82%E3%81%AE%E8%87%AA%E5%8B%95%E8%B3%BC%E5%85%A5buybargains)
        - [きのみ自動回収（GetBerries）](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%89%E3%83%BB%E3%82%B7%E3%83%BC%E3%83%AB%E3%83%89%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3#%E3%81%8D%E3%81%AE%E3%81%BF%E8%87%AA%E5%8B%95%E5%9B%9E%E5%8F%8Egetberries)
        - [ハネ自動回収（GetFeathers）](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%89%E3%83%BB%E3%82%B7%E3%83%BC%E3%83%AB%E3%83%89%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3#%E3%83%8F%E3%83%8D%E8%87%AA%E5%8B%95%E5%9B%9E%E5%8F%8Egetfeathers)
        - [ワット自動回収（GetWatts）](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%89%E3%83%BB%E3%82%B7%E3%83%BC%E3%83%AB%E3%83%89%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3#%E3%83%AF%E3%83%83%E3%83%88%E8%87%AA%E5%8B%95%E5%9B%9E%E5%8F%8Egetwatts)
        - [自動IDくじ（TryLotoID）](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%89%E3%83%BB%E3%82%B7%E3%83%BC%E3%83%AB%E3%83%89%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3#%E8%87%AA%E5%8B%95id%E3%81%8F%E3%81%98trylotoid)
    - [マックスレイドバトル周回（AutoRaid）](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%89%E3%83%BB%E3%82%B7%E3%83%BC%E3%83%AB%E3%83%89%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3#%E3%83%9E%E3%83%83%E3%82%AF%E3%82%B9%E3%83%AC%E3%82%A4%E3%83%89%E3%83%90%E3%83%88%E3%83%AB%E5%91%A8%E5%9B%9Eautoraid)
    - [あまいミツとふしぎなアメの合成（CombineHoneyAndCandy）](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%89%E3%83%BB%E3%82%B7%E3%83%BC%E3%83%AB%E3%83%89%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3#%E3%81%82%E3%81%BE%E3%81%84%E3%83%9F%E3%83%84%E3%81%A8%E3%81%B5%E3%81%97%E3%81%8E%E3%81%AA%E3%82%A2%E3%83%A1%E3%81%AE%E5%90%88%E6%88%90combinehoneyandcandy)
    - [自動タマゴ孵化（HatchEggs）](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%89%E3%83%BB%E3%82%B7%E3%83%BC%E3%83%AB%E3%83%89%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3#%E8%87%AA%E5%8B%95%E3%82%BF%E3%83%9E%E3%82%B4%E5%AD%B5%E5%8C%96%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3hatcheggs-plugin)
    - [バトルタワー周回（LoopBattleTower）](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%89%E3%83%BB%E3%82%B7%E3%83%BC%E3%83%AB%E3%83%89%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3#%E3%83%90%E3%83%88%E3%83%AB%E3%82%BF%E3%83%AF%E3%83%BC%E5%91%A8%E5%9B%9E%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3loopbattletower-plugin)
    - [トーナメント周回（LoopTournament）](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%89%E3%83%BB%E3%82%B7%E3%83%BC%E3%83%AB%E3%83%89%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3#%E3%83%88%E3%83%BC%E3%83%8A%E3%83%A1%E3%83%B3%E3%83%88%E5%91%A8%E5%9B%9E%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3looptournament-plugin)
    - [ポケモン自動逃がし（ReleasePokemons）](https://github.com/Almtr/joycontrol-plugins/wiki/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%89%E3%83%BB%E3%82%B7%E3%83%BC%E3%83%AB%E3%83%89%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3#%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%E8%87%AA%E5%8B%95%E9%80%83%E3%81%8C%E3%81%97%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3releasepokemons-plugin)