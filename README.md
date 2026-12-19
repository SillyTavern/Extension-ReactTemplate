# Extension-ReactTemplate
Template repository for SillyTavern extensions using React and Webpack.

## How to use

1. Click "Use this template" on the GitHub page.
2. Create a new repository and clone it to your local machine.
3. Open the repository in your code editor and run `npm install`.
4. Edit the `manifest.json` file.
5. Describe your extension in `listing.json`. The extension library in SillyTavern shows it. See [Extension Listings](https://docs.sillytavern.app/for-contributors/extension-listings/) for all fields, and answer the six questions in `touches`.
6. Write the source code in `src` directory.
7. When you're ready to test - run `npm run build`.
8. Minimized bundle will appear in `dist`, ready to be plugged into SillyTavern.

> [!TIP]
> If you want to test your extension live, clone the repo into the `/public/scripts/extensions/third-party` of your SillyTavern installation.
