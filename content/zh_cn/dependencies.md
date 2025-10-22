## II. Dependencies
## II. 依赖
### Explicitly declare and isolate dependencies
### 显式声明依赖关系（ *dependency* ）

Most programming languages offer a packaging system for distributing support libraries, such as [CPAN](http://www.cpan.org/) for Perl or [Rubygems](http://rubygems.org/) for Ruby.
大多数编程语言都会提供一个打包系统，用来为各个类库提供打包服务，就像 Perl 的 [CPAN](http://www.cpan.org/) 或是 Ruby 的 [Rubygems](http://rubygems.org/) 。

Libraries installed through a packaging system can be installed system-wide (known as "site packages") or scoped into the directory containing the app (known as "vendoring" or "bundling").
通过打包系统安装的类库可以是系统级的（称之为 "site packages"），或仅供某个应用程序使用，部署在相应的目录中（称之为 "vendoring" 或 "bunding"）。

**A twelve-factor app never relies on implicit existence of system-wide packages.**
**12-Factor规则下的应用程序不会隐式依赖系统级的类库。**

It declares all dependencies, completely and exactly, via a *dependency declaration* manifest.
它一定通过 *依赖清单* ，确切地声明所有依赖项。

Furthermore, it uses a *dependency isolation* tool during execution to ensure that no implicit dependencies "leak in" from the surrounding system.
此外，在运行过程中通过 *依赖隔离* 工具来确保程序不会调用系统中存在但清单中未声明的依赖项。

The full and explicit dependency specification is applied uniformly to both production and development.
这一做法会统一应用到生产和开发环境。

For example, [Bundler](https://bundler.io/) for Ruby offers the `Gemfile` manifest format for dependency declaration and `bundle exec` for dependency isolation.
例如， Ruby 的 [Bundler](https://bundler.io/) 使用 `Gemfile` 作为依赖项声明清单，使用 `bundle exec` 来进行依赖隔离。

In Python there are two separate tools for these steps -- [Pip](http://www.pip-installer.org/en/latest/) is used for declaration and [Virtualenv](http://www.virtualenv.org/en/latest/) for isolation.
Python 中则可分别使用两种工具 -- [Pip](http://www.pip-installer.org/en/latest/) 用作依赖声明， [Virtualenv](http://www.virtualenv.org/en/latest/) 用作依赖隔离。

Even C has [Autoconf](http://www.gnu.org/s/autoconf/) for dependency declaration, and static linking can provide dependency isolation.
甚至 C 语言也有类似工具， [Autoconf](http://www.gnu.org/s/autoconf/) 用作依赖声明，静态链接库用作依赖隔离。

No matter what the toolchain, dependency declaration and isolation must always be used together -- only one or the other is not sufficient to satisfy twelve-factor.
无论用什么工具，依赖声明和依赖隔离必须一起使用，否则无法满足 12-Factor 规范。

One benefit of explicit dependency declaration is that it simplifies setup for developers new to the app.
显式声明依赖的优点之一是为新进开发者简化了环境配置流程。

The new developer can check out the app's codebase onto their development machine, requiring only the language runtime and dependency manager installed as prerequisites.
新进开发者可以检出应用程序的基准代码，安装编程语言环境和它对应的依赖管理工具，只需通过一个 *构建命令* 来安装所有的依赖项，即可开始工作。

They will be able to set up everything needed to run the app's code with a deterministic *build command*.
例如，Ruby/Bundler 下使用 `bundle install`，而 Clojure/[Leiningen](https://github.com/technomancy/leiningen#readme) 则是 `lein deps`。

For example, the build command for Ruby/Bundler is `bundle install`, while for Clojure/[Leiningen](https://github.com/technomancy/leiningen#readme) it is `lein deps`.
12-Factor 应用同样不会隐式依赖某些系统工具，如 ImageMagick 或是`curl`。

Twelve-factor apps also do not rely on the implicit existence of any system tools.
即使这些工具存在于几乎所有系统，但终究无法保证所有未来的系统都能支持应用顺利运行，或是能够和应用兼容。

Examples include shelling out to ImageMagick or `curl`.
如果应用必须使用到某些系统工具，那么这些工具应该被包含在应用之中。

While these tools may exist on many or even most systems, there is no guarantee that they will exist on all systems where the app may run in the future, or whether the version found on a future system will be compatible with the app.
If the app needs to shell out to a system tool, that tool should be vendored into the app.
