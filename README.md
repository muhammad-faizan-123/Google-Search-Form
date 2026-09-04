# Google Search — CS50W Project 0

A responsive recreation of Google's search interface developed as **Project 0 of Harvard University's CS50's Web Programming with Python and JavaScript (CS50W)**.

The project recreates the main Google Search page, and Google Advanced Search interfaces using HTML and CSS, with forms configured to submit searches through Google's search URL parameters.

## Live Demo

View Live Website: https://muhammad-faizan-123.github.io/Google-Search-Form/

## Features

- Google Search page
- Google Advanced Search
- Advanced Search form with multiple search parameters
- Responsive layouts for different screen sizes
- Navigation between the search pages

## Technologies Used

- HTML5
- CSS3
- CSS Grid
- CSS Media Queries

## Google Search Functionality

The search forms use HTML form submission with Google's search URL.

### Google Search

The main search form submits the user's search query using the `q` parameter.

### Google Advanced Search

The Advanced Search form implements Google's search parameters, including:

- `as_q` — all of these words
- `as_epq` — exact word or phrase
- `as_eq` — none of these words
- `as_sitesearch` — site or domain
- `as_filetype` — file type
- `as_qdr` — last update
- `lr` — language
- `cr` — region
- `tbs` — usage rights

## Responsive Design

The project includes responsive layouts using CSS media queries.

The interface was tested across different viewport sizes to ensure that the search pages and Advanced Search form adapt to smaller screens.

## Project Structure

```text
Google Search Form/
├── index.html (with internal css)
├── advancedSearch.html (with internal css)
├── logo/
│   └── google_logo.png/
└── README.md
```

> The project structure above should be adjusted to match the actual final folder structure of the repository.

## Screenshots

### Google Search

![Google Search](screenshots/google-search.png)

### Google Advanced Search

![Google Advanced Search](screenshots/google-advanced-search.png)

### Responsive Design

![Responsive Design](screenshots/responsive-design.png)

## Learning Objectives

This project was developed to practice:

- Structuring webpages using HTML
- Creating forms and submitting GET requests
- Working with URL query parameters
- Styling interfaces with CSS
- Using Flexbox and CSS Grid for layout
- Implementing responsive designs with media queries
- Recreating an existing interface from a visual reference
- Using Git and GitHub for version control

## Course

This project was completed as part of:

**CS50's Web Programming with Python and JavaScript (CS50W)**

**Project 0 — Search**

## Learning Objectives

This project was developed to practice:

- Structuring webpages using HTML
- Creating forms and submitting GET requests
- Working with URL query parameters
- Styling interfaces with CSS
- Using Flexbox and CSS Grid for layout
- Implementing responsive designs with media queries
- Recreating an existing interface from a visual reference
- Using Git and GitHub for version control

## Author

Muhammad Faizan
