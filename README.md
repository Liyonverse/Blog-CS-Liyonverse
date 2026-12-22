import pypandoc

markdown = """# Liyonverse CS Blog

> **Disclaimer:** This is a personal learning project created to explore static site generation, GitHub Pages, and automated deployment workflows. The main goal is to learn by building and publishing a technical blog, while practising how to document and demonstrate computer science and programming concepts. It is not intended to represent an advanced web development project or a production-grade publishing platform. Please consider its learning purpose when evaluating this repository.

## About the Project

Liyonverse CS Blog is a personal technical blog built with **Hugo** and published using **GitHub Pages**.

The blog is a place to document my learning journey, write about computer science and programming concepts, and share explanations of topics I practise while studying software development.

Rather than focusing only on writing articles, this project also gives me practical experience with static site generation, repository management, GitHub Pages, and GitHub Actions workflows.

## Goals

- Learn how to build a static website using Hugo.
- Understand how GitHub Pages hosts and publishes a website.
- Gain practical experience with GitHub Actions workflows.
- Learn the process of building and deploying a website from a GitHub repository.
- Practise writing technical articles and explaining programming concepts.
- Build a personal space to document my computer science learning journey.

## Technologies & Tools

- **Hugo** – Static site generator.
- **GitHub Pages** – Website hosting.
- **GitHub Actions** – Build and deployment automation.
- **Git & GitHub** – Version control and repository management.
- **Markdown** – Writing blog posts and documentation.
- **Hugo Terminal Theme** – Website theme.

## Features

- Static, lightweight technical blog.
- Articles about computer science and programming concepts.
- Markdown-based content creation.
- Hugo-powered static site generation.
- Deployment through GitHub Pages.
- GitHub Actions workflow for automating the build and deployment process.

## Deployment Workflow

The website is maintained in a GitHub repository and published through GitHub Pages.

The general deployment process is:

1. Create or update blog content using Markdown.
2. Push the changes to the GitHub repository.
3. GitHub Actions runs the configured workflow.
4. Hugo builds the static website.
5. The generated website is deployed to GitHub Pages.

The workflow provides practical experience with basic CI/CD concepts and automated website deployment.

## Learning Outcomes

Through this project, I am practising:

- Static site generation with Hugo.
- Website hosting with GitHub Pages.
- GitHub Actions and workflow configuration.
- Basic CI/CD concepts.
- Git and GitHub version control.
- Writing technical documentation with Markdown.
- Explaining programming and computer science concepts.
- Maintaining and improving a personal technical blog.

## Project Scope

This project is primarily a learning and knowledge-sharing platform. Its purpose is to demonstrate concepts I learn and gain hands-on experience with the tools used to build and publish a static website.

It is not designed as a complex web application. The focus is on learning the publishing workflow, understanding the tools, and improving the content over time.

## Author

**Liyon**

An aspiring Software Engineer focused on learning software development, backend engineering, and building practical projects.

## Live Website

Visit the blog: **[Liyonverse CS Blog](https://liyonverse.github.io/Blog-CS-Liyonverse/)**

## License

Unless otherwise stated, the blog's source code and configuration are available under the repository's license. Individual articles and other content may have separate copyright or usage terms.
"""

output_path = "/mnt/data/README_Liyonverse_CS_Blog.md"
pypandoc.convert_text(
    markdown,
    "md",
    format="md",
    outputfile=output_path,
    extra_args=["--standalone"],
)
print(f"Created: {output_path}")
