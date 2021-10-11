# How to use this template

## With Github templates

1. Install required tools:

   ```
   npm install -g yo @plone/generator-volto ejs
   ```

1. [Create a new repository from volto-frontend-template](https://github.com/eea/volto-frontend-template/generate) - make sure the new reposity name ends with `-frontend`, e.g.: `custom-frontend`

1. Clone your new repository on your local machine like:

   ```
   git clone https://github.com/eea/custom-frontend
   ```

1. Bootstrap Volto project

   ```
   yo @plone/volto custom-frontend --skip-install --addon @eeacms/volto-eea-kitkat --workspace src/addons/*
   ```

1. Run bootstrap

   ```
   cd custom-frontend
   node bootstrap
   ```

1. See changes and commit:

   ```
   git diff
   git add .
   git commit -m "Initial commit"
   git push
   ```
