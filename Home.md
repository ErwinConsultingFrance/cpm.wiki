Welcome to the cpm wiki!

Cpm allows you to create, publish and install custom layouts


# Install CWPM

* Install [node.js](https://nodejs.org/en/)
* npm install -g cwpm

# Install Custom Layout

the list of existing custom layouts with evolve version can be found here 
https://github.com/casewise/evolve-layouts/blob/master/README.md
Follow the following steps to add a custom layout to evolve

* via windows command go in C:\Casewise\Evolve\Site\bin or the corresponding installation folder of Evolve
* if not exist, create evolve.json file https://raw.githubusercontent.com/casewise/evolve-layouts/master/evolve.json
* Add the package you need in dependencies
* cpm --install 

# Create a Custom Layout 

* cpm --name CustomLayoutName
* it's strongly advised to create a github for your new layout

# Publish a custom layout 

Required:
* ask access to https://github.com/casewise/evolve-layouts repository which contains all evolve custom layouts (Pouya.Mohtacham@casewise.com)
* clone this repository in the folder of your choice

In your custom layout folder:

* Fill in package.json mandatory fields : name, version, evolve-version
* It's strongly advised to fields non-mandatory fields : wiki,repository and description
* cpm --package (level of modification patch|minor|major)
* cpm --register (path of evolve-layouts repository)
* commit and push the modifications in evolve-layouts repository


