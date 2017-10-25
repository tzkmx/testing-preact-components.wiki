Webpack command line invocation for manually build bundle:

    webpack --output-filename da.js --entry .\index.js \
    --module-bind "js=babel-loader?presets=env&plugins=transform-react-jsx" \
    --module-bind css=css-loader \
    --output-public-path="file:///C:/test/" \
    --resolve-alias "./style=./style.css"
    --display verbose --watch

In preact Component modules, `import {h, Component}` is recommended, as well including:

    /** @jsx h */

In order to plugins transform-react-jsx makes the right calls.

Beware with Definitions using DefinePlugin in preact.config.js, they are not available inside Components, you must import them outside of the class definitions first
