# frozen_string_literal: true

source "https://rubygems.org"

gemspec

gem "rake", "~> 13.0"

group :development do
  gem "rubocop", "~> 1.80", require: false
  gem "rubocop-performance", "~> 1.26", require: false
  gem "rubocop-rake", "~> 0.7", require: false
  gem "rubocop-rspec", "~> 3.0", require: false
  gem "rubocop-thread_safety", "~> 0.8", require: false
end

group :test do
  gem "async", require: false # runs conformance-kit's fiber example; never a runtime dependency
  gem "conformance-kit", "~> 0.5", require: false # concurrency conformance gates (zoolutions/phlex-reactive#363)
  gem "pdf-inspector", "~> 1.3", require: false
  gem "pdf-reader", "~> 2.12", require: false
  gem "rspec", "~> 3.13"
  gem "simplecov", require: false
end

group :benchmark do
  gem "benchmark-ips", require: false
  gem "prawn", require: false
  gem "prawn-table", require: false
  # The third `rake bench` lane: an HTML-to-PDF engine in Rust, precompiled for
  # Linux and macOS. `rake bench` runs without it and says so. Its precompiled
  # gems stop below Ruby 4.1 and its source gem doesn't build there, so it isn't
  # installed on 4.1 until upstream publishes gems for it.
  install_if -> { Gem.ruby_version < Gem::Version.new("4.1.dev") } do
    gem "sghtmltopdf", "~> 0.5.1", require: false
  end
  gem "stackprof", require: false
end
