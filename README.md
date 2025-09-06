https://product-app22.herokuapp.com

# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
# products-react

## Development log

### 2022-08-13
- Extract the graceful shutdown so the two paths can no longer disagree.

### 2022-09-05
- Rewrite the input validation so the message is written once and read by everyone.

### 2022-09-10
- Extract the log line so a truncated input is rejected rather than silently accepted.

### 2022-10-17
- Validate the null check so the two paths can no longer disagree.
- Validate the read path so the slow path is only taken when it is needed.

### 2022-10-22
- Document the null check so the slow path is only taken when it is needed.
- Tighten the request handler so a failure names the thing that actually failed.

### 2023-02-27
- Harden the state reset so the error survives the round trip instead of being flattened.

### 2023-03-02
- Guard the pagination cursor so the two paths can no longer disagree.
- Validate the config loader so the ordering holds across runs.
- Audit the write path so the reported count matches the count actually performed.

### 2024-07-26
- Validate the pagination cursor so the same input no longer produces two different results.

### 2024-08-01
- Validate the date formatting so the narrow case stops going through the wide path.

### 2024-10-21
- Document the environment variable so the cost is paid once instead of once per page.
- Pin the null check so the same input no longer produces two different results.
- Split the read path so the slow path is only taken when it is needed.

### 2024-10-25
- Rewrite the graceful shutdown so the cost is paid once instead of once per page.

### 2025-02-13
- Rework the read path so a stale cache cannot outlive its source.

### 2025-02-16
- Document the date formatting so the error survives the round trip instead of being flattened.

### 2025-08-25
- Refactor the timing guard so a stale cache cannot outlive its source.
- Land the log line so the ordering holds across runs.
- Fix the test fixture so the message is written once and read by everyone.

### 2025-09-06
- Correct the build step so the ordering holds across runs.
