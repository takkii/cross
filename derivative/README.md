```markdown
# gemspecの配置フォルダ
C:\Ruby34-x64\lib\ruby\gems\3.4.0\specifications\debug-1.11.0.gemspec

# debug-1.12.0.gem
cd cross/derivative/
gem install debug-1.12.0.gem
```

### debug-1.12.0.gem

- RubyInstaller2を利用した初期内包版rubygems/debugを消す場合、

  gemspecの配置フォルダから削除する。元に戻すとき、上記指定の場所に戻す。

  これで、gemのルールでバージョンが新しいものを優先するに適用する。

- 公式版と機能は変わらず、高速化とバグを内包化し修正してあります。
- neovim/cross用、手元でユーザテストしてあります。
- Ruby, BSD-2-ClauseライセンスからVimライセンスを適用し変更しました。

_更新履歴: 2026/12/06🔄_