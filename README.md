# Assignment 2 – Post Dashboard

## Description
This project demonstrates handling real-world asynchronous behavior in React.
It focuses on side effects, async state management, and clean separation of concerns.

## File Organization
- api/postsApi.js: Handles data fetching using Fetch API
- reducer/postsReducer.js: Manages async state with useReducer
- App.jsx: Coordinates side effects, state, and UI logic
- components/: Pure presentational components

## Features
- Fetching posts from an external API
- Loading, error, and empty state handling
- Filtering posts using controlled input
- Derived state used for filtering

## Challenges
- Managing async logic without side effects in reducers
- Correct usage of useEffect cleanup
- Understanding derived state vs stored state
