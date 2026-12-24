# Smart Shopping India

A bilingual (Hindi + English) static shopping-guide website for shoppers in India. It is designed to be hosted on GitHub Pages and includes category filters, guide search, and Amazon.in search links.

## Publish with GitHub Pages

This repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`. Enable Pages with **Settings → Pages → Build and deployment → Source: GitHub Actions**. The workflow deploys on pushes to `main`; once enabled, check the **Actions** tab for the Pages deployment and visit:

`https://iahmedjunidi-rk.github.io/smart-shopping-india/`

## Amazon Associates setup

The site currently links to Amazon.in search results **without affiliate tracking**. After your Amazon.in Associates application is approved:

1. Edit `index.html` and set `ASSOCIATE_TAG` to the tracking ID Amazon issued you (use its exact value, commonly ending in `-21`).
2. The site will then append that ID to the Amazon.in links and show the qualifying-purchases disclosure.
3. Commit the change and confirm it is visible on the live site.

Do not add an ID before it is issued to you. Prices, availability, ratings, and product details are not quoted here because they can change; visitors should confirm current details on Amazon.in. This website is independent and is not endorsed by Amazon.
