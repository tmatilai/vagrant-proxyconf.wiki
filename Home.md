## Documentation

* Latest release: http://tmatilai.github.io/vagrant-proxyconf/
* Development version: https://github.com/tmatilai/vagrant-proxyconf#readme

## Installing a pre-release version

* A [released](https://rubygems.org/gems/vagrant-proxyconf) pre-release version:
```sh
vagrant plugin install --plugin-source https://rubygems.org/ --plugin-prerelease vagrant-proxyconf
```
* Development version from git repository:
```sh
git clone https://github.com/tmatilai/vagrant-proxyconf.git
cd vagrant-proxyconf
[git checkout <branch>]
bundle
bundle exec rake build
vagrant plugin install pkg/vagrant-proxyconf-*.gem
```
