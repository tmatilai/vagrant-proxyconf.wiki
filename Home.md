## Documentation

* Latest release: http://tmatilai.github.io/vagrant-proxyconf/
* Development version: https://github.com/tmatilai/vagrant-proxyconf#readme

## Installing a pre-release version

* A [released](https://rubygems.org/gems/vagrant-proxyconf) pre-release version:

  ```
  vagrant plugin install --plugin-source https://rubygems.org/ --plugin-prerelease vagrant-proxyconf
  ```

* Development version from git repository:

  ```
  git clone https://github.com/tmatilai/vagrant-proxyconf.git
  cd vagrant-proxyconf

  # Optionally check out other than the master branch
  git checkout <branch>

  # If you don't have Ruby installed, you can use <path/to/vagrant>/embedded/bin/gem>.
  # If you have Docker you can use the Ruby image:
  # docker run -it --rm -v ${PWD}:/usr/src/myapp -w /usr/src/myapp ruby:2.6 gem build vagrant-proxyconf.gemspec
  gem build vagrant-proxyconf.gemspec

  vagrant plugin install vagrant-proxyconf-*.gem
  ```

  Paths to Vagrant's embedded gem:
  * Linux: `/opt/vagrant/embedded/bin/gem`
  * OS X: `/Applications/Vagrant/embedded/bin/gem`
