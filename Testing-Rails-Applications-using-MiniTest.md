## Things to consider 
- What testing frameworks we want to use?
  + Minitest
  + RSpec
  + etc
- What assertion styles we want to use?
  + Minitest: `assert`(default), `must`, `should`, etc
  + RSpec: `expect`
- What types of test data we want to use?
  + fixture
  + factory
  + etc

---

## Quick comparison of Minitest v RSpec

```
                    Minitest            RSpec
-------------------------------------------------------
docs                fewer               more
functionalities     fewer               more
number of lines     1500                10000             x10 difference
assertion syntax    assert()            expect()
speed               a little faster     a little slower   (Arguably no much different)
rails               default             third party
popularity          less but growing?   more
hack                pure Ruby           metaprogramming
```

- [testing-3-ways-rspec-minitest-test-unit [video]](https://rubyoffrails.com/videos/12-testing-3-ways-rspec-minitest-test-unit)
  + This is a great video to see three testing frameworks in action.

### Opinions out there
- [My experience with Minitest and RSpec](https://tenderlovemaking.com/2015/01/23/my-experience-with-minitest-and-rspec.html) by @tenderlove

> A professional developer should be able to work in either one of these because they essentially do the same thing: test your code.

- [7 REASONS I'M STICKING WITH MINITEST AND FIXTURES IN RAILS](http://brandonhilkert.com/blog/7-reasons-why-im-sticking-with-minitest-and-fixtures-in-rails/)

### Our discussions
- It can be stressful to find "stylistically-correct english like" matchers for testing.
  + Solution: Sticking to variants of `assert` with pure Ruby code by default.
- It is good to be able to split testing code into logical blocks, which enhances readability and ease in identifying what causes errors.
  + Solution: Using spec-style `describe` blocks.

### Our decisions
- Let's use Minitest with `describe do ... end` blocks.
- Let's use `assert()` and its variants by default.

---

## Quick comparison of fixture v factory

### Fixture
- advantages
  +
- disadvantages
  + In the test, it is not clear where a piece of data came from and how it is set up.
  + A piece of data was defined in some code, somewhere else.
  + Maintaining fixtures of more complex records can be tedious.
  + Whenever a column would be added or changed in the schema, all fixtures needed to be changed by hand.

### Factory
- advantages
  + Maintains simple definitions in a single place.
  + Manages all data related to the current test in the test itself when you need to. 

- disadvantages
  + In a large system, calling one factory may silently create many associated records, which accumulates to make the whole test suite slow (more on that later). As a guideline, always try to create the smallest amount of data needed to make the test work.

- [Rails Testing Antipatterns: Fixtures and Factories](https://semaphoreci.com/blog/2014/01/14/rails-testing-antipatterns-fixtures-and-factories.html)

---

## Setup MiniTest in Rails

- Use `minitest-rails` gem [[docs](https://github.com/blowmage/minitest-rails)]

`test_helper.rb`

```rb
require 'minitest/rails'
```

### Setup generator

`config/application.rb`

```rb
# https://github.com/blowmage/minitest-rails
config.generators do |g|
  g.test_framework :minitest, spec: true, fixture: false
end
```

### Setup Minitest + Capybara + Poltergeist integration

- For testing JavaScript

`test/test_helper.rb`

```rb
require 'minitest/rails/capybara'
require 'capybara-screenshot/minitest'
require "capybara/poltergeist"
Capybara.javascript_driver = :poltergeist
```

`test/features/*_test.rb`

```rb
require "test_helper"

feature "layout" do

  scenario do
    Capybara.current_driver = Capybara.javascript_driver

    # test here

  end
end
```

### Generate a feature test

```bash
$ rails g minitest:feature hello
Running via Spring preloader in process 98114
      create  test/features/hello_test.rb
```

### Open snapshot on the browser

#### A: `launchy` gem [[docs](https://github.com/copiousfreetime/launchy)]
- It will open the browser and display a snapshot at your desired location in a test.
- Add `save_and_open_page` in your test code.

#### B: `capybara-screenshot` gem [[docs](https://github.com/mattheworiordan/capybara-screenshot)]
- When a test fails, it will save a screenshot as a file.
- The file URI will be displayed in the terminal.

### Monitor test coverage
- Use simplecov gem [[docs](https://github.com/colszowka/simplecov)]
- Open `coverage/index.html`

---

## Documentations / resources
- [http://guides.rubyonrails.org/testing.html](http://guides.rubyonrails.org/testing.html)
- [http://docs.seattlerb.org/minitest/](http://docs.seattlerb.org/minitest/)
- [minitest cookbook](http://chriskottom.com/minitestcookbook/) - **$39**
- [Minitest でテスト、Rails のテスト (その1)](http://qiita.com/5t111111/items/5bb86896f85ac9cfc43f)

### Example setups
- [https://mattbrictson.com/minitest-and-rails](https://mattbrictson.com/minitest-and-rails)
- [http://www.rubytutorial.io/how-to-test-an-autocomplete-with-rails/](http://www.rubytutorial.io/how-to-test-an-autocomplete-with-rails/)