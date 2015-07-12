Start Development
=================

To start you need to `install` all the dependencies inside `bower.json` and `package.json` files which inside `/static` folder.
```sh
#this command is to install everything inside `bower.json` file.
bower update
```

After finished isntalled `bower` dependencies next is `npm` dependencies
```sh
#this command is to install everything inside `package.json` file.
npm install
```

When everything installed you just need to run `grunt` service to compiled and watch the change for the `css` and `js` files. it also watch change for the `Gruntfile.json`.

```sh
#this is the default syntax for watch.
grunt
```

For production you need to run
```sh
#this will run `uglify` which will minified `css` and `js` files.
grunt build
```

> To make everything run correctly you must have `node.js`, `npm service`, `bower service` and `sass` installed.