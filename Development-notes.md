Webpack command line invocation for manually build bundle:

    webpack --output-filename da.js --entry .\index.js \
    --module-bind "js=babel-loader?presets=env&plugins=transform-react-jsx" \
    --module-bind css=css-loader
