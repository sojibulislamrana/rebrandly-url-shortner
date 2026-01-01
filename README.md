# URL Shortener - Clone of Rebrandly

## Project Overview

This project is a **URL shortening** and **link management** web application, similar to **Rebrandly**. The goal of this project is to create a platform where users can shorten URLs, manage them, and track analytics such as click rates, sources, and regions. This will be a full-stack web application with features including user authentication, link shortening, custom short links, and a dashboard to manage and track URLs.

### Key Technologies Used
- **Frontend**: React.js (or Vue.js) for building the user interface.
- **Backend**: Node.js (Express) or Python (Flask/Django) for the server and API.
- **Database**: MongoDB or PostgreSQL for storing URLs and user data.
- **Authentication**: JWT (JSON Web Tokens) or OAuth for secure user authentication.
- **Link Shortening**: Using base62 or similar encoding for generating unique short URLs.
- **Analytics**: Tracking link clicks (geographic location, device, etc.) for each shortened URL.

## Features

The application should include the following features:

### 1. **URL Shortening**
   - Users can paste a long URL and receive a shortened link.
   - Option for **custom short URLs** (e.g., `yourbrand.link/customslug`).
   - Generate a unique, random short URL if the user does not provide one.

### 2. **Link Management Dashboard**
   - Users can view, edit, and delete their shortened URLs.
   - View analytics for each shortened URL, including:
     - **Click count** (total clicks).
     - **Geographic location** of clicks.
     - **Device/browser** data.
   - Option to mark links as **active** or **inactive**.

### 3. **User Authentication**
   - Users can create an account, log in, and manage their shortened links.
   - **Email verification** upon account creation.
   - **Password reset** functionality.
   - **JWT Authentication** for session management.

### 4. **Analytics**
   - Track and display metrics for each shortened URL (e.g., clicks per day, regions, devices).
   - Display analytics in a **clean, user-friendly dashboard**.
   - Option to **export** analytics data (e.g., CSV download).

### 5. **API for External Use (Optional)**
   - Provide a simple API for external applications to integrate the URL shortening service.

### 6. **SEO & Branding**
   - Customize the look of shortened URLs with the user's custom branding.
   - Option for **custom domains** for professional use (e.g., `brandlink.com/xyz`).


