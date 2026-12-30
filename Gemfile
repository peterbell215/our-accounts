source "https://rubygems.org"

# Fail loudly when running under the wrong Ruby.  Without this, a shell left on a different rvm ruby just
# reports the bundle's gems as missing, which is a confusing way to find out.
ruby file: ".ruby-version"

# Bundle edge Rails instead: gem "rails", github: "rails/rails", branch: "main"
gem "rails", "~> 8.1.4"

# The modern asset pipeline for Rails [https://github.com/rails/propshaft]
gem "propshaft"

# Use sqlite3 as the database for Active Record
gem "sqlite3", ">= 2.1"

# Use the Puma web server [https://github.com/puma/puma]
gem "puma", ">= 5.0"

# Use JavaScript with ESM import maps [https://github.com/rails/importmap-rails]
gem "importmap-rails"

# Hotwire's SPA-like page accelerator [https://turbo.hotwired.dev]
gem "turbo-rails"

# Hotwire's modest JavaScript framework [https://stimulus.hotwired.dev]
gem "stimulus-rails"

# Build JSON APIs with ease [https://github.com/rails/jbuilder]
gem "jbuilder"

# Provide monetization features for Rails applications
gem "money-rails"

# Required to process input records
gem "csv"

# Use Active Model has_secure_password [https://guides.rubyonrails.org/active_model_basics.html#securepassword]
gem "bcrypt", "~> 3.1.7"

# The second factor.  rotp is the TOTP arithmetic of RFC 6238; rqrcode draws the enrolment QR, which is
# rendered as inline SVG on the server because there is no JavaScript build step here to add one to.
gem "rotp"
gem "rqrcode"

# Proposes which counterparties are the same payee, for MergeSuggester.  The names come from statement
# descriptions the bank has truncated and numbered, so telling one payee's variants from a payment rail
# ("LNK", "PAYPAL *") is a judgement about what the words mean rather than a string comparison — four
# string heuristics were measured against the real names first and only one avoided false groups.
gem "anthropic"

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem "tzinfo-data", platforms: %i[ windows jruby ]

# Use the database-backed adapters for Rails.cache, Active Job, and Action Cable
gem "solid_cache"
gem "solid_queue"
gem "solid_cable"

# Reduces boot times through caching; required in config/boot.rb
gem "bootsnap", require: false

# Deploy this application anywhere as a Docker container [https://kamal-deploy.org]
gem "kamal", require: false

# Add HTTP asset caching/compression and X-Sendfile acceleration to Puma [https://github.com/basecamp/thruster/]
gem "thruster", require: false

# Use Active Storage variants [https://guides.rubyonrails.org/active_storage_overview.html#transforming-images]
# gem "image_processing", "~> 1.2"

group :development, :test do
  # See https://guides.rubyonrails.org/debugging_rails_applications.html#debugging-with-the-debug-gem
  gem "debug", platforms: %i[ mri windows ], require: "debug/prelude"

  # Static analysis for security vulnerabilities [https://brakemanscanner.org/]
  gem "brakeman", require: false

  # Omakase Ruby styling [https://github.com/rails/rubocop-rails-omakase/]
  gem "rubocop-rails-omakase", require: false
end

group :test do
  gem "rspec-rails", "~> 8.0"
  # Pinned to the upstream fix for Chrome 158+, which rejects the "*" origin that 3.40.0 passes when it
  # resets the browser between system specs.  Return to a released version once one includes it.
  gem "capybara", github: "teamcapybara/capybara", ref: "2171fc39b8"
  gem "selenium-webdriver"

  # Use FactoryBot to generate test data
  gem "factory_bot_rails"
end

group :development do
  # Use console on exceptions pages [https://github.com/rails/web-console]
  gem "web-console"
end
