# Vagrantでのデバッグ方法
/torigoya_factory
ディレクトリの直下にホストでtorigoya_package_scriptsをgit cloneします．
```
.
├── app
├── apt_repository
├── database
├── installed_binaries
├── packages_shadow
├── placeholder
├── tmp
└── torigoya_package_scripts
```
このような構造になります．

デバッグ中は，`torigoya_package_scripts`をホストから直接編集することで，ゲストの環境に自動的に反映されます．度々gitでcommitする必要はありません．

ゲストの内部でfactoryの起動方法は，
```
cd /vagrant/app
sudo bundle exec ruby web-frontend.rb
```
となります．


## インストールパス
### edge
`<プログラム名>.head`

(例) dmd

`dmd.head`

### versiond
`<プログラム名>.<version>`

(例) dmd

`dmd.2.065.0`