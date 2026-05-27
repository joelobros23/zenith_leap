# Zenith Leap - HBH0GJ2

<p align="center">
  <img src="https://via.placeholder.com/800x300/F0E68C/000000?text=Zenith+Leap+-+Reach+Your+Summit" alt="Zenith Leap Banner" width="800">
</p>

## Table of Contents

*   [About the Project](#about-the-project)
    *   [Why Zenith Leap?](#why-zenith-leap)
    *   [Who is Zenith Leap For?](#who-is-zenith-leap-for)
    *   [Project Status](#project-status)
*   [Key Features](#key-features)
*   [Technologies Used](#technologies-used)
*   [Getting Started](#getting-started)
    *   [Prerequisites](#prerequisites)
    *   [Installation](#installation)
    *   [Configuration](#configuration)
    *   [Database Setup](#database-setup)
    *   [Running the Application](#running-the-application)
*   [Running Tests](#running-tests)
*   [API Documentation](#api-documentation)
*   [Project Structure](#project-structure)
*   [Deployment](#deployment)
*   [Roadmap & Future Enhancements](#roadmap--future-enhancements)
*   [Contributing](#contributing)
    *   [How to Contribute](#how-to-contribute)
    *   [Code of Conduct](#code-of-conduct)
*   [License](#license)
*   [Contact & Support](#contact--support)
*   [Acknowledgements](#acknowledgements)

---

## 🚀 About the Project

Welcome to **Zenith Leap - HBH0GJ2**! This project, identified internally as HBH0GJ2, is an ambitious and innovative Ruby on Rails web application designed to be the ultimate platform for professional growth, skill development, and collaborative learning. Zenith Leap empowers individuals to identify their career aspirations, acquire new skills, connect with mentors, share knowledge, and collectively "leap" towards their personal and professional zeniths.

In today's fast-paced world, staying relevant and continuously evolving is paramount. Traditional learning paths often fall short in providing the dynamic, peer-driven, and personalized experiences that modern professionals need. Zenith Leap bridges this gap by creating a vibrant ecosystem where learning is not a solitary journey but a shared adventure. It's more than just a platform; it's a community dedicated to mutual upliftment.

### Why Zenith Leap?

We believe that everyone has untapped potential waiting to be unleashed. The inspiration behind Zenith Leap stems from the desire to:

*   **Democratize Access to Mentorship:** Connecting aspiring professionals with experienced mentors should be seamless and accessible, not a gate-kept secret.
*   **Foster Skill Mastery:** Provide structured and self-directed paths for acquiring in-demand skills, leveraging both curated content and community contributions.
*   **Build a Supportive Community:** Create a space where users can discuss challenges, celebrate successes, and offer constructive feedback in a positive environment.
*   **Empower Knowledge Sharing:** Encourage experts and enthusiasts alike to share their insights, tutorials, and resources, enriching the collective knowledge base.
*   **Track Growth Visually:** Give users clear visibility into their progress, achievements, and contributions, making the journey rewarding.

### Who is Zenith Leap For?

Zenith Leap is meticulously crafted for:

*   **Ambitious Professionals:** Individuals looking to upskill, reskill, or transition careers.
*   **Aspiring Entrepreneurs:** Those seeking guidance, resources, and connections to launch and grow their ventures.
*   **Experienced Mentors:** Professionals eager to give back to the community, share their wisdom, and shape the next generation of leaders.
*   **Lifelong Learners:** Anyone passionate about continuous improvement and exploring new domains.
*   **Team Leaders & Managers:** Organizations can also leverage Zenith Leap to foster internal learning initiatives and employee development.

### Project Status

[![Build Status](https://github.com/your-username/zenith-leap/workflows/CI/badge.svg)](https://github.com/your-username/zenith-leap/actions?query=workflow%3ACI)
[![Test Coverage](https://coveralls.io/repos/github/your-username/zenith-leap/badge.svg?branch=main)](https://coveralls.io/github/your-username/zenith-leap?branch=main)
[![Ruby Version](https://img.shields.io/badge/Ruby-3.2.2-red.svg)](https://www.ruby-lang.org/en/)
[![Rails Version](https://img.shields.io/badge/Rails-7.0.8-blue.svg)](https://rubyonrails.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Contributors](https://img.shields.io/github/contributors/your-username/zenith-leap.svg)](https://github.com/your-username/zenith-leap/graphs/contributors)
[![Code Style: RuboCop](https://img.shields.io/badge/code%20style-rubocop-brightgreen.svg)](https://github.com/rubocop/rubocop)

Zenith Leap - HBH0GJ2 is currently under active development. The core functionalities are in place, and we are continuously refining existing features, squash bugs, and implementing new exciting capabilities based on our roadmap and community feedback. We are committed to maintaining a robust, scalable, and user-friendly application. We welcome contributions from developers, designers, and domain experts!

---

## ✨ Key Features

Zenith Leap comes packed with a powerful suite of features designed to facilitate an unparalleled learning and growth experience:

*   **Robust User Authentication & Authorization:**
    *   Secure user registration, login, and password management powered by `Devise`.
    *   Role-based access control (`Pundit`) to manage permissions for different user types (e.g., Learner, Mentor, Administrator).
    *   Social login options (e.g., Google, GitHub, LinkedIn - _planned_).

*   **Dynamic User Profiles:**
    *   Personalized profiles showcasing skills, interests, professional background, achievements, and learning goals.
    *   Ability to upload profile pictures and cover images (`Active Storage`).
    *   Public/private profile settings.

*   **Comprehensive Skill Management:**
    *   Extensive skill taxonomy with categories and subcategories.
    *   Users can add, endorse, and rate skills.
    *   Search and filter users by specific skills to find collaborators or mentors.

*   **Curated Learning Paths:**
    *   Create and follow structured learning paths tailored to specific career goals or skill sets.
    *   Paths can include articles, videos, external links, projects, and quizzes.
    *   Progress tracking and completion badges for motivation.

*   **Resource & Content Sharing:**
    *   Users can publish articles, tutorials, and share external resources (links, videos).
    *   Categorization and tagging system for easy discoverability.
    *   Content moderation tools for administrators.

*   **Interactive Mentorship Matching:**
    *   Algorithm-driven matching system connecting learners with suitable mentors based on skills, goals, and interests.
    *   One-on-one messaging and scheduling tools for mentorship sessions.
    *   Mentor availability and topic preferences.

*   **Engaging Discussion Forums & Comments:**
    *   Dedicated forums for various topics, allowing users to ask questions, share insights, and engage in discussions.
    *   Commenting system for articles and resources.
    *   Upvoting/downvoting for posts and comments.

*   **Real-time Notifications:**
    *   Instant notifications for new messages, mentorship requests, content updates, and forum activity.
    *   Configurable notification preferences.

*   **Powerful Search & Discovery:**
    *   Full-text search across users, skills, learning paths, articles, and forum posts.
    *   Advanced filtering options to narrow down results.

*   **Dashboard & Analytics (User & Admin):**
    *   Personalized user dashboards showing progress, recommendations, and recent activity.
    *   Admin dashboards with insights into user activity, content popularity, and system health.

*   **Responsive Design:**
    *   Optimized for seamless experience across desktops, tablets, and mobile devices using a modern CSS framework.

---

## 🛠️ Technologies Used

Zenith Leap is built on a robust and modern technology stack, primarily leveraging the power of Ruby on Rails:

*   **Frontend:**
    *   **HTML5:** Semantic markup for web content.
    *   **SCSS (Sass):** Preprocessor for writing maintainable and scalable CSS.
    *   **JavaScript:** Enhancing user interactivity.
    *   **Hotwire (Turbo & Stimulus):** For building fast, modern single-page-like applications with minimal JavaScript.
    *   **Bootstrap 5:** A popular CSS framework for responsive and consistent UI design.

*   **Backend:**
    *   **Ruby 3.2.2:** The elegant and powerful programming language.
    *   **Ruby on Rails 7.0.8:** The full-stack web application framework, leveraging MVC architecture.
    *   **PostgreSQL:** Robust and scalable relational database for data persistence.

*   **Gems & Libraries:**
    *   **Devise:** Flexible authentication solution for Rails.
    *   **Pundit:** Minimal authorization solution for Rails.
    *   **Active Storage:** For handling file uploads (e.g., profile pictures, resource attachments).
    *   **Sidekiq:** Efficient background processing for tasks like sending notifications, processing images, and complex data operations.
    *   **Redis:** In-memory data store, primarily used by Sidekiq for job queues and caching.
    *   **Kaminari:** Simple, powerful, and clean pagination.
    *   **dotenv-rails:** For loading environment variables from a `.env` file in development.
    *   **Ransack:** For advanced search functionalities.
    *   **FriendlyId:** For creating user-friendly URLs (slugs).
    *   **Action Text:** Rich text editor for content creation.

*   **Testing:**
    *   **RSpec:** Behavior-driven development framework for Ruby.
    *   **Capybara:** Integration testing tool to simulate user interactions.
    *   **Factory Bot:** For creating test data efficiently.
    *   **Shoulda Matchers:** Common matchers for RSpec.

*   **Development Tools:**
    *   **Bundler:** Ruby gem management.
    *   **RuboCop:** Ruby static code analyzer and formatter.
    *   **foreman/heroku-cli:** For running multiple processes locally and interacting with Heroku.

---

## 🚀 Getting Started

To get a local copy of Zenith Leap up and running for development and testing, follow these detailed instructions.

### Prerequisites

Ensure you have the following installed on your development machine:

*   **Ruby:** Version 3.2.2 or higher. We recommend using a Ruby version manager like `rbenv` or `RVM`.
    *   [rbenv installation guide](https://github.com/rbenv/rbenv#installation)
    *   [RVM installation guide](https://rvm.io/rvm/install)
    ```bash
    ruby -v # Should output something like "ruby 3.2.2..."
    ```
*   **Ruby on Rails:** Version 7.0.8 or higher.
    ```bash
    rails -v # Should output something like "Rails 7.0.8"
    ```
    If not installed, run:
    ```bash
    gem install rails
    ```
*   **Bundler:** Gem manager.
    ```bash
    gem install bundler
    ```
*   **PostgreSQL:** Relational database management system.
    *   [PostgreSQL Downloads](https://www.postgresql.org/download/)
    *   Ensure the PostgreSQL server is running.
*   **Node.js:** JavaScript runtime. Version 16 or higher.
    *   [Node.js Downloads](https://nodejs.org/en/download/)
*   **Yarn:** JavaScript package manager.
    *   [Yarn Installation](https://classic.yarnpkg.com/lang/en/docs/install/)
*   **Redis:** In-memory data store (for Sidekiq and caching).
    *   [Redis Quick Start](https://redis.io/docs/getting-started/installation/)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/zenith-leap.git
    cd zenith-leap
    ```

2.  **Install Ruby Gems:**
    ```bash
    bundle install
    ```
    This will install all the necessary Ruby libraries defined in `Gemfile`.

3.  **Install JavaScript dependencies:**
    ```bash
    yarn install
    ```
    This will install all the necessary Node.js packages defined in `package.json`.

### Configuration

Zenith Leap utilizes environment variables for sensitive data and configuration. We use `dotenv-rails` for local development.

1.  **Create a `.env` file:**
    Copy the example environment file:
    ```bash
    cp .env.example .env
    ```
2.  **Edit `.env`:** Open the `.env` file and fill in any required values.
    *   `DATABASE_URL`: Typically `postgresql://localhost/zenith_leap_development` (or adjust if you have a different PostgreSQL setup).
    *   `REDIS_URL`: Typically `redis://localhost:6379/0`.
    *   `DEVISE_SECRET_KEY`: Generate a strong secret key (e.g., using `rails secret`).
    *   `MAILER_SENDER`: e.g., `no-reply@zenithleap.com`
    *   `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_BUCKET_NAME`: If using AWS S3 for Active Storage. For local development, `Disk` service is usually sufficient (configured in `config/storage.yml`).

3.  **Setup Rails Credentials (for production-like secrets):**
    For sensitive production secrets (e.g., API keys for external services, production database credentials), Rails uses encrypted credentials.
    ```bash
    EDITOR="code --wait" rails credentials:edit
    ```
    (Replace `code --wait` with your preferred text editor command, e.g., `nano`, `vim`, `subl -w`).
    Add keys like `secret_key_base`, `mailchimp_api_key`, `google_oauth_client_id`, etc.

### Database Setup

1.  **Create the PostgreSQL database:**
    ```bash
    rails db:create
    ```
    This command creates `zenith_leap_development` and `zenith_leap_test` databases based on your `config/database.yml`.

2.  **Run database migrations:**
    ```bash
    rails db:migrate
    ```
    This applies all pending database schema changes.

3.  **Seed the database (optional but recommended):**
    ```bash
    rails db:seed
    ```
    This populates your development database with initial data (e.g., admin user, sample skills, categories) defined in `db/seeds.rb`. Check `db/seeds.rb` for default credentials for the admin user if one is created.

### Running the Application

Zenith Leap requires both the Rails server and the Sidekiq background job processor to be running.

1.  **Start the Rails server:**
    ```bash
    rails s
    ```
    This will start the web server, typically on `http://localhost:3000`.

2.  **Start Sidekiq:**
    Open a **new terminal tab/window** in the project root directory and run:
    ```bash
    bundle exec sidekiq
    ```
    This starts the background job processor. You can access the Sidekiq dashboard at `http://localhost:3000/sidekiq` (authentication required, usually for admin users).

3.  **Access Zenith Leap:**
    Open your web browser and navigate to `http://localhost:3000`.

    You should now be able to register a new user, or log in with any seeded admin credentials.

---

## 🧪 Running Tests

We are committed to maintaining a high level of code quality and stability through comprehensive testing.

1.  **Run all RSpec tests:**
    ```bash
    bundle exec rspec
    ```
    This command will execute all specs in the `spec/` directory.

2.  **Run specific test files:**
    ```bash
    bundle exec rspec spec/models/user_spec.rb
    ```
    Replace `spec/models/user_spec.rb` with the path to the spec file you wish to run.

3.  **Run tests with verbose output:**
    ```bash
    bundle exec rspec --format documentation
    ```

4.  **Test Coverage:**
    We use SimpleCov to track test coverage. After running tests, an HTML report will be generated in `coverage/index.html`. Open this file in your browser to view the coverage details.

---

## 📖 API Documentation

Zenith Leap provides a robust JSON API for programmatic access to its features. While a fully public API for third-party integrations is on the roadmap, the internal API is well-structured and follows RESTful principles.

Detailed API documentation can be found (or will be found) at:
*   `/api-docs` (using tools like Swagger/OpenAPI, _planned_)
*   Within the `docs/api` directory (if static documentation is preferred).

**Key API Endpoints (examples):**
*   `/api/v1/users` - User management
*   `/api/v1/skills` - Skill taxonomy and endorsement
*   `/api/v1/learning_paths` - Learning path management
*   `/api/v1/articles` - Content interaction
*   `/api/v1/mentorship_requests` - Mentorship program interactions

All API requests typically require authentication (e.g., JWT, API Key, or token-based authentication).

---

## 📁 Project Structure

Understanding the project structure can help you navigate the codebase more effectively.

```
zenith-leap/
├── app/                            # Core application code
│   ├── assets/                     # Stylesheets, JavaScript, images
│   ├── channels/                   # ActionCable websockets
│   ├── controllers/                # Request handling logic
│   ├── helpers/                    # View helpers
│   ├── javascript/                 # Hotwire (Stimulus controllers), custom JS
│   ├── jobs/                       # Active Job classes (e.g., for Sidekiq)
│   ├── mailers/                    # Email templates and logic
│   ├── models/                     # Database models, business logic
│   ├── views/                      # HTML templates (ERB)
│   └── policies/                   # Pundit authorization policies
├── bin/                            # Executable scripts (rails, rake, setup)
├── config/                         # Application configuration (database, routes, initializers)
├── db/                             # Database schema, migrations, seed data
├── lib/                            # Custom utility modules and libraries
├── log/                            # Application logs
├── public/                         # Public assets (e.g., favicons, static pages)
├── storage/                        # Active Storage local storage (development)
├── spec/                           # RSpec tests (models, controllers, features, etc.)
├── tmp/                            # Temporary files
├── vendor/                         # Third-party code (not managed by Bundler/Yarn)
├── .env.example                    # Example environment variables file
├── .rubocop.yml                    # RuboCop configuration for code style
├── Gemfile                         # Ruby dependencies
├── Rakefile                        # Rake tasks
├── README.md                       # This file
└── ...
```

---

## ☁️ Deployment

Zenith Leap is designed for cloud deployment and can be hosted on various platforms.

**General Deployment Steps (Platform Dependent):**

1.  **Environment Configuration:** Ensure all environment variables (database URLs, secret keys, cloud storage credentials, Redis URL) are properly set in your hosting environment.
2.  **Database Provisioning:** Provision a PostgreSQL database instance.
3.  **Redis Provisioning:** Provision a Redis instance for Sidekiq and caching.
4.  **Asset Compilation:** Precompile assets for production: `RAILS_ENV=production bundle exec rails assets:precompile`.
5.  **Database Migrations:** Run migrations on the production database: `RAILS_ENV=production bundle exec rails db:migrate`.
6.  **Start Processes:**
    *   Web server (e.g., Puma, Passenger, Unicorn).
    *   Background job processor (Sidekiq).
7.  **Monitor:** Set up logging and monitoring tools.

**Recommended Platforms:**

*   **Heroku:** Easiest for quick deployments. Zenith Leap is designed to work well with Heroku's buildpacks.
*   **AWS (ECS, EC2, Elastic Beanstalk):** For more control and scalability.
*   **DigitalOcean (App Platform, Droplets):** A good balance of control and ease of use.
*   **Docker:** We are working on providing Docker images and `docker-compose` files for easier containerized deployments.

For more detailed deployment guides, please refer to the documentation of your chosen hosting provider.

---

## 📈 Roadmap & Future Enhancements

Zenith Leap is an evolving platform, and we have an exciting vision for its future. Our roadmap includes:

*   **Gamification Elements:**
    *   Points, badges, and leaderboards for active participation and skill acquisition.
    *   Challenges and quests to guide users through learning paths.
*   **AI-Powered Recommendations:**
    *   Intelligent content and mentor recommendations based on user profiles, activity, and learning goals.
    *   Personalized learning path suggestions.
*   **Integration with External APIs:**
    *   Connect with LinkedIn for profile syncing and professional network expansion.
    *   Integrate with popular learning platforms (e.g., Coursera, Udemy) for external course tracking.
    *   Calendar integrations for mentorship session scheduling.
*   **Mobile Application Development:**
    *   Native iOS and Android apps for an even more seamless mobile experience.
    *   Hybrid app options using React Native or Flutter.
*   **Advanced Analytics & Reporting:**
    *   More in-depth insights for users on their growth and contributions.
    *   Enhanced reporting for administrators on platform engagement and content performance.
*   **Team & Organization Features:**
    *   Support for companies to create private learning environments for their employees.
    *   Team-based challenges and shared learning resources.
*   **Multilingual Support:**
    *   Internationalization (i18n) to support multiple languages.
*   **Enhanced Rich Text Editor:**
    *   More advanced features for content creation using Action Text, including media embedding and code blocks.

We encourage the community to contribute ideas and help us shape the future of Zenith Leap!

---

## 🤝 Contributing

We welcome contributions of all kinds! Whether you're a developer, designer, writer, or just an enthusiast, your input is invaluable in making Zenith Leap - HBH0GJ2 better.

### How to Contribute

To contribute, please follow these steps:

1.  **Fork the repository:** Start by forking the Zenith Leap repository to your GitHub account.
    ```bash
    git clone https://github.com/your-username/zenith-leap.git
    ```
2.  **Create a new branch:** For each new feature or bug fix, create a dedicated branch. Use descriptive names like `feature/add-mentor-matching` or `bugfix/profile-image-upload`.
    ```bash
    git checkout -b feature/your-awesome-feature
    ```
3.  **Make your changes:**
    *   Write clean, maintainable, and well-documented code.
    *   Ensure your code adheres to our [Code of Conduct](#code-of-conduct) and [Code Style](#code-style).
    *   **Write tests** for your changes. New features should have corresponding tests, and bug fixes should include a test that reproduces the bug before the fix.
4.  **Run tests:** Before committing, ensure all existing tests pass and your new tests also pass.
    ```bash
    bundle exec rspec
    ```
5.  **Commit your changes:** Write clear and concise commit messages.
    ```bash
    git commit -m "feat: Add user profile editing functionality"
    ```
    (We follow Conventional Commits guidelines).
6.  **Push to your fork:**
    ```bash
    git push origin feature/your-awesome-feature
    ```
7.  **Create a Pull Request (PR):**
    *   Go to the original Zenith Leap repository on GitHub.
    *   Click on "New Pull Request" and select your branch.
    *   Provide a detailed description of your changes, including why they are needed and how they were tested.
    *   Link to any relevant issues.

We will review your PR as soon as possible and provide feedback. Thank you for your contribution!

**Found a Bug?**
If you encounter a bug, please open an [issue](https://github.com/your-username/zenith-leap/issues) on GitHub. Include:
*   A clear and descriptive title.
*   Steps to reproduce the bug.
*   Expected behavior.
*   Actual behavior.
*   Screenshots or error messages if applicable.

**Feature Request?**
Have an idea for a new feature or improvement? Open an [issue](https://github.com/your-username/zenith-leap/issues) and label it as `enhancement`. Describe your idea, its potential benefits, and how it might work.

### Code Style

We enforce a consistent code style using `RuboCop`. Please ensure your code passes RuboCop checks before submitting a PR.

*   You can run RuboCop locally with:
    ```bash
    bundle exec rubocop
    ```
*   To auto-correct some offenses:
    ```bash
    bundle exec rubocop -A
    ```

### Code of Conduct

To ensure a welcoming and inclusive environment for everyone, we adhere to a [Code of Conduct](CODE_OF_CONDUCT.md). Please read it before participating.

---

## 📄 License

Zenith Leap - HBH0GJ2 is open-source software licensed under the [MIT License](LICENSE).

This means you are free to use, modify, and distribute this software, even for commercial purposes, provided you include the original copyright and license notice in any copy of the software/source code.

For full details, see the `LICENSE` file in the repository.

---

## 📧 Contact & Support

We are always happy to help and hear from you!

*   **GitHub Issues:** For bug reports, feature requests, and general questions about the codebase, please open an [issue](https://github.com/your-username/zenith-leap/issues).
*   **Email:** For private inquiries, partnerships, or more sensitive matters, you can reach the core team at [support@zenithleap.com](mailto:support@zenithleap.com).
*   **Community Forum:** (_Planned_) A dedicated forum for discussions, tips, and peer-to-peer support.

Follow our organization's GitHub profile ([github.com/your-organization](https://github.com/your-organization)) to stay updated on new releases and projects.

---

## 🙏 Acknowledgements

We extend our sincere gratitude to:

*   **The Ruby and Ruby on Rails communities:** For creating such an incredible ecosystem and powerful tools.
*   **All contributors:** Those who have submitted code, reported bugs, or suggested features. Your dedication fuels this project.
*   **The creators of all open-source libraries and gems:** Without your hard work, Zenith Leap would not be possible.
*   **Our early testers and users:** Your feedback is invaluable in shaping the platform.

Thank you for being a part of the Zenith Leap journey! Let's reach new heights together.