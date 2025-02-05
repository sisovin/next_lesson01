# Next.js Lesson-01: Counter Application

A simple Counter application built with Next.js 15.1.6, demonstrating client-side state management and component architecture.

## Features

- Interactive counter with increment, decrement, and reset functionality
- Responsive design using Tailwind CSS
- Client-side state management with React hooks
- Custom font integration with Geist Sans and Geist Mono

## Project Structure

```bash
next_lesson01/
├── app/
│   ├── Counter.js        # Client-side counter component
│   ├── layout.js         # Root layout with font configuration
│   ├── page.js           # Main page component
│   └── globals.css       # Global styles
```

## Getting Started

1. Clone this repository
2. Install dependencies:

```bash
npm install
```

3. Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the application.

## Key Components

### Counter Component (

Counter.js

)

- Client-side component using React's useState hook
- Features increment, decrement, and reset buttons
- Styled with Tailwind CSS

### Layout (`layout.js`)

- Configures Geist Sans and Geist Mono fonts
- Provides base HTML structure
- Applies font variables and antialiasing

### Home Page (`page.js`)

- Main page layout with responsive grid
- Integrates the Counter component
- Includes footer with external links

## Technology Stack

- Next.js 14
- React
- Tailwind CSS
- next/font for optimized font loading

## Development

Make changes to the files and see them reflected immediately in your browser:

-

Counter.js

for counter logic and UI
-

layout.js

for app-wide configurations
-

page.js

 for main page structure

## Author of the Project

Author: **[Chieng Sisovin](https://github.com/sisovin)**

## GitHub Integration Steps

1. **Initialize Git Repository:**

   ```sh
   git init
   ```

2. **Add Remote Repository:**

   ```sh
   git remote add origin https://github.com/sisovin/next_lesson01.git
   ```

3. **Commit and Push Changes:**

   ```sh
   git add .
   git commit -m "Initial commit"
   git push -u origin main
   ```

```
