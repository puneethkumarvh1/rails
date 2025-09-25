# 🚀 Ruby on Rails

[![Build Status](https://github.com/rails/rails/workflows/CI/badge.svg)](https://github.com/rails/rails/actions)
[![Gem Version](https://badge.fury.io/rb/rails.svg)](https://badge.fury.io/rb/rails)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Welcome to **Ruby on Rails** - the web-application framework that includes everything needed to create database-backed web applications according to the [Model-View-Controller (MVC)](https://en.wikipedia.org/wiki/Model-view-controller) pattern.

## ✨ What's Rails?

Rails is a full-stack web framework written in Ruby that emphasizes convention over configuration and follows the principle of "don't repeat yourself" (DRY). It's designed to make programming web applications easier by making assumptions about what every developer needs to get started.

Understanding the MVC pattern is key to understanding Rails. MVC divides your application into three layers: Model, View, and Controller, each with a specific responsibility.

## 🏗️ Architecture Overview

### Model Layer

The _**Model layer**_ represents the domain model (such as Account, Product, Person, Post, etc.) and encapsulates the business logic specific to your application. In Rails, database-backed model classes are derived from `ActiveRecord::Base`. 

[Active Record](activerecord/README.rdoc) allows you to present the data from database rows as objects and embellish these data objects with business logic methods. Although most Rails models are backed by a database, models can also be ordinary Ruby classes, or Ruby classes that implement a set of interfaces as provided by the [Active Model](activemodel/README.rdoc) module.

### View Layer

The _**View layer**_ is composed of "templates" that are responsible for providing appropriate representations of your application's resources. Templates can come in a variety of formats, but most view templates are HTML with embedded Ruby code (ERB files). Views are typically rendered to generate a controller response or to generate the body of an email. In Rails, View generation is handled by [Action View](actionview/README.rdoc).

### Controller Layer

The _**Controller layer**_ is responsible for handling incoming HTTP requests and providing a suitable response. Usually, this means returning HTML, but Rails controllers can also generate XML, JSON, PDFs, mobile-specific views, and more. Controllers load and manipulate models, and render view templates in order to generate the appropriate HTTP response.

In Rails, incoming requests are routed by Action Dispatch to an appropriate controller, and controller classes are derived from `ActionController::Base`. Action Dispatch and Action Controller are bundled together in [Action Pack](actionpack/README.rdoc).

## 🛠️ Core Components

[Active Record](activerecord/README.rdoc), [Active Model](activemodel/README.rdoc), [Action Pack](actionpack/README.rdoc), and [Action View](actionview/README.rdoc) can each be used independently outside Rails.

### Additional Rails Components

In addition to the core MVC components, Rails also comes with:

- 📧 **[Action Mailer](actionmailer/README.rdoc)** - A library to generate and send emails
- 📬 **[Action Mailbox](actionmailbox/README.md)** - A library to receive emails within a Rails application
- ⚡ **[Active Job](activejob/README.md)** - A framework for declaring jobs and making them run on a variety of queuing backends
- 🔌 **[Action Cable](actioncable/README.md)** - A framework to integrate WebSockets with a Rails application
- 📁 **[Active Storage](activestorage/README.md)** - A library to attach cloud and local files to Rails applications
- 📝 **[Action Text](actiontext/README.md)** - A library to handle rich text content
- 🔧 **[Active Support](activesupport/README.rdoc)** - A collection of utility classes and standard library extensions that are useful for Rails, and may also be used independently outside Rails

## 🚀 Getting Started

### Prerequisites

- Ruby 3.1+ (recommended)
- SQLite3, MySQL, or PostgreSQL
- Node.js and Yarn (for asset pipeline)

### Installation & Setup

1. **Install Rails** at the command prompt if you haven't yet:

	```bash
	$ gem install rails
	```

2. **Create a new Rails application**:

	```bash
	$ rails new myapp
	```

   where "myapp" is your application name.

3. **Navigate to your app and start the server**:

	```bash
	$ cd myapp
	$ bin/rails server
	```
   Run with `--help` or `-h` for options.

4. **Visit your application**:
   
   Go to `http://localhost:3000` and you'll see the Rails bootscreen with your Rails and Ruby versions.

5. **Start building**! Follow the guidelines to develop your application. You may find the following resources handy:
    * 📚 [Getting Started with Rails](https://guides.rubyonrails.org/getting_started.html)
    * 📖 [Ruby on Rails Guides](https://guides.rubyonrails.org)
    * 🔗 [The API Documentation](https://api.rubyonrails.org)
    * 🎓 [Rails Tutorial](https://railstutorial.org)

## 🤝 Contributing

We encourage you to contribute to Ruby on Rails! Please check out the [Contributing to Ruby on Rails guide](https://edgeguides.rubyonrails.org/contributing_to_ruby_on_rails.html) for guidelines about how to proceed. [Join us!](https://contributors.rubyonrails.org)

### Security Issues

Trying to report a possible security vulnerability in Rails? Please check out our [security policy](https://rubyonrails.org/security) for guidelines about how to proceed.

### Code of Conduct

Everyone interacting in Rails and its sub-projects' codebases, issue trackers, chat rooms, and mailing lists is expected to follow the Rails [code of conduct](https://rubyonrails.org/conduct).

## 📄 License

Ruby on Rails is released under the [MIT License](https://opensource.org/licenses/MIT).

---

<div align="center">

**Made with ❤️ by the Rails community**

[Website](https://rubyonrails.org) • [Documentation](https://guides.rubyonrails.org) • [API](https://api.rubyonrails.org) • [Community](https://rubyonrails.org/community)

</div>
