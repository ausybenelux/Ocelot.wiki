When you have never worked on this project before you must go trough some basic installation steps. 

###### IMPORTANT !!!
When you are working on the [CrossCheck](https://github.com/Crosscheck/VagrantDrupalDev) Vagrant box you can skip to **2.1.1**

* install [rvm](http://rvm.io/) `\curl -sSL https://get.rvm.io | bash -s stable`
* install [node](http://nodejs.org/) `brew install node`
* install [grunt](http://gruntjs.com/) `npm install -g grunt-cli`


### 2.1.1 Install correct ruby version

  * When you browse to the theme folder, the .ruby-version file checks if you have the proper ruby version installed. If you don't rvm will prompt you with the command(**rvm install ruby-2.0.0-p481**) to run and to install the right ruby version, this can take some time.

Output when you browse to the folder:

    `ruby-2.0.0-p481 is not installed.`
    `To install do: 'rvm install ruby-2.0.0-p481'`

### 2.1.2 Setup the gemset to use

When you successfully installed this ruby version, you should create a gemset:
    
  * Change the name of `crosscheck_theme` to the real name of the theme 
  in your `.ruby-gemset` file, also in the `.ruby-version` file change it to ruby-2.0.0-p481@**yourthemename** <br><br>

  * Cd out and in the folder again, this will create the gemset with that name specified in `.ruby-gemset` for you, <br>
  **with this gemset the project it's gems are isolated, this is the same for every developer that works on this project.**<br><br>

  * You can also create and use the gemset yourself by doing
  `rvm gemset create crosscheck_theme && rvm gemset use crosscheck_theme`

### 2.1.3 Install gems from Gemfile to gemset

The final step is to install all the gems that are specified in the Gemfile so your gemset is complete. When you created the gemset `bundle` was included in the gemset.
  So you should use it te create your bundle.

run `bundle install` to install all gems

### 2.1.4 Extra gem, rvm, bundle related commands
Here are some extra commands that you can run for easier understanding gemsets, gems and rvm.

  * rvm list (displays all installed ruby versions)
  * gem list (displays all local gems installed in gemset)
  * rvm gemset list (displays all gemsets for current folder/ruby install)
  * rvm gemset help (displays help commands)
  * rvm help (displays help commands)
  * gem help commands (displays all the commands available for gem)

### 2.2.1 install npm packages with node

This will download the npm packages that are specified in the package.json file.
In this project mainly grunt plugins and grunt itself.

  * run: `npm install;`
  * additionaly you can try : `npm help;` for more information

### 2.2.2 Compiling and building procedure

  * `grunt watch` *([grunt](http://gruntjs.com/) watches all files described in watch task)*
  * `grunt watch:scss` *(watches all .scss files)*
  * `grunt` *(executes default grunt task compass:app, coffee, jshint)*
  * `grunt deploy` *(executes deploy grunt task compass:deploy, coffee, jshint, concat, uglify, imagemin)*

### 2.2.3 General theme Structure:
  
    crosscheck_theme.info
    Gemfile
    Gemfile.lock
    Gruntfile.coffee
    package.json
    template.php
    .gitignore
    .jshintrc
    .ruby-gemset
    .ruby-version
    templates/
    assets/
      css/
      font/
      img/
      js/
      scss/