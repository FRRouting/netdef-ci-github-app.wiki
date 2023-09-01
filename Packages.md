# Ruby

The system was developed using ruby 3.0.2, but it is possible to use the most current versions.
We only use this one because it is the default version of the package in Debian.

Suggestion: Install ruby version through RVM (https://rvm.io/rvm/install)

# Gems

You can install the gems through bundler or by manually installing the gems through the packages released in the distro.

Bundler: `bundle install`

## Gem packages

- puma
- ruby-json
- ruby-jwt
- ruby-netrc
- ruby-octokit
- ruby-otr-activerecord
- ruby-pg
- ruby-sidekiq
- ruby-sidekiq-cron
- ruby-sinatra
- rubocop
- ruby-database-cleaner
- ruby-factory-bot
- ruby-faker
- ruby-rack-test
- ruby-rubocop-performance
- ruby-rspec
- ruby-webmock

# Database

The project was developed using PostgreSQL, but you can use it with other types of relational databases.
Just install the gem to connect to the database.

To do so, just configure the config/database.yml file in the project and run the commands:

`rake db:create # To create the database you want`

`rake db:migrate # To run the migrations `
