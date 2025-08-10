# AI Pull Request Size & Complexity Forecaster

An AI-powered tool that automatically analyzes Git pull requests to predict complexity, estimated review time, and risk levels using Google Vertex AI and historical PR data.

## 🚀 Features

- **Automated PR Analysis** - Triggers on PR creation/update via CI/CD webhooks
- **Complexity Scoring** - Uses Vertex AI to analyze code semantics and change patterns  
- **Risk Assessment** - Identifies high-risk changes and suggests testing focus areas
- **Review Time Prediction** - Estimates review effort based on historical data patterns
- **Seamless Integration** - Works with GitHub/GitLab through automated comments and status checks

## 🏗️ Architecture

Built on Google Cloud Platform with Vertex AI for semantic analysis and BigQuery for historical data learning. See [Architecture Diagram](docs/architecture.md) for detailed component interactions.

## 🛠️ Tech Stack

- **Backend**: Kotlin Spring Boot on Google Cloud Run
- **AI/ML**: Google Vertex AI (Text-Bison model)
- **Data**: Google BigQuery for analytics, Cloud Storage for caching
- **CI/CD**: GitHub Actions / GitLab CI integration
- **APIs**: GitHub/GitLab REST APIs for PR interactions
