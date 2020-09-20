# Repo Setup Guide

## Repo Folder Structure Overview:

Looking at the source, you should see a folder structure that looks similar to the image below. There are a lot of files here, so this section gives some insight into what each file is for and hopes to demystify the magic behind our write, test, commit workflow

![image-20200919224532767](C:%5CUsers%5CSamarth%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20200919224532767.png)

- `.github/workflows`
    - These files define the [Github Actions](https://github.com/marinater/useCloudFS/actions) you see configured for our project
    - At the moment there is only `validate.yml`, which is currently set up to automatically run ESLint (a style checker) and run any tests that we've written
    - In the future, we will also write an Action to automatically publish master branch commits to NPM
- `demo`
    - Where we will write our example website
- `dist`
    - The final product of our compilation gets output here when we run `yarn build`
- `node_modules`
    - Whenever we run `yarn add package-xyz`, `package-xyz` is downloaded from somewhere on the internet and put into this folder
    - You'll see this in almost all node projects
    - If you think about it, the goal of our project is to make it so that someone can do `yarn add usecloudfs` and have our project get added to their `node_modules` folder!
- `src`
    - This is where our react hook code goes
- `.eslint.js`
    - This contains a configuration for the style rules for our project
    - VS Code should detect this file and highlight violations of these style rules, and can be set up to automatically fix these issues as well
    - Run `yarn check-style` to see a list of all style issues to confirm or if ES Lint it does not work in you editor
    - Current configuration is very minimal but will be expanded on later
        - Requires tab indentation with an indentation level of 4
        - Limits empty lines at the start and end of a file
        - Enforces no unnecessary semi-colons at the end of lines
    - `tsconfig.json` and `rollup.config.js`
        - Rollup is a "JavaScript Bundler". Very briefly, it takes the code we develop, performs some automated transformations, and puts it into and output folder (`dist` in our case)
        - The current configuration does the following
            - Compiles our TypeScript code into normal JavaScript according to our `tsconfig.json` configuration file
            - Creates special files with `.d.ts` file endings so developers using TypeScript can restore the type information we stripped out in the previous step
            - Changes ES Module syntax (`import react, { useState} from 'react'`) into the corresponding CommonJS syntax that a browser can understand
            - Packages code that you `yarn add`ed to the project so the output folder is completely self-sufficient
    - `jest.config.js`
        - Jest is JavaScript testing framework
        - Files that end with `.test.[js, jsx, ts, tsx]` are test cases that we've written
            - For example, a file named `useCounter.test.tsx` might be created to test the file `useCounter.tsx`
        - Run tests with `yarn test`
    - `package.json` and `yarn.lock`
        - `node_modules` can potentially have a lot of files in it, so sharing it along with your code can be very impractical
        - Instead, information about what packages our code depends on, is stored in `package.json`
            - Sending a `package.json` file is sufficient to recreate the entire `node_modules` folder, since all the package files are hosted on NPM's repository!
        - `yarn.lock` stores more specific information about the exact versions of each package installed and results in more reproducible dependency lists (although it is technically optional)
        - `package.json` also defines some short scripts that can be used to run commands
            - For example, running `yarn build` is the equivalent of running `yarn rollup -c` and running `yarn check-style` is the same as running `yarn eslint ./src --ext .js,.jsx,.ts,.tsx`
        - `package.json` also has general information about our project, like it's name, GitHub repo, and license
    - `.gitignore` and `.npmignore`
        - These files tell `git` and `npm` which files to exclude from their respective repositories when pushing changes to them
    - `LICENSE` and `readme.md`
        - Contain general info about the project and the terms of use