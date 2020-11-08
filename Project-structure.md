The `itchy-cordova` repository itself (before running `npm install` or anything else) is structured like this: 
```
.
├── asset/
│   └── (various static assets like images, icons, etc)
├── resources/
│   └── android/
│       └── (icon files and splash screens for Android)
├── scripts/
│   └── (all JavaScript scripts)
├── styles/
│   └── (all LESS stylesheets)
├── .gitignore (list of files/folders for Git to ignore)
├── .unibeautifyrc.json (beautifier configuration)
├── config.xml (Cordova app configuration)
├── index.html (front page of app)
├── project.html (project viewer)
├── search.html (search page)
├── package.json (package tracker for NPM)
├── package-lock.json (package lock for NPM)
└── README.md (README file for GitHub and more)
```

After you're familiar with the structure, you can look at the [LESS stylesheet documentation]() if you're interested in how the application looks or the [JavaScript module documentation]() if you want to improve or add functionality.