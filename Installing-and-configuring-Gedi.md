# Prerequisites

* Java 8 or higher (if Java 15 or higher is used, see [below](#Java-15))
* Ant for the build script

# Installation
There are three ways to install Gedi

## Installing Gedi (basic)

Download Gedi by choosing the current version from the [releases tab](https://github.com/florianerhard/gedi/releases) and unpack it into any directory (e.g. /home/erhard/Programs/Gedi)

## Installing Gedi (advanced)

Clone the repository:

```bash
git clone git@github.com:erhard-lab/gedi.git
```

and run the build script:

```bash
buildworkspace.bash <directory>
```
This will copy some files to the given directory (if omitted: $HOME/.gedi/build) and compile them into a jar file using ant.

## Installing Gedi (Developer)

Clone the repository:

```bash
git clone git@github.com:erhard-lab/gedi.git
```

Import all projects into Eclipse and make sure Eclipse builds the java files in to the corresponding `bin` directories. 

# Configuration
1. Locate the directory containing the `gedi` script (it also contains the file `gedi.jar` as well as the subdirectory `lib` containing several `jar` files; for the developer version it contains the Eclipse project folders)

2. Make sure the `gedi` script is executable:
   - Always call it with its full path:
	```bash
	/home/erhard/Programs/Gedi/Gedi_1.0.6 -e Version
	```
   - or put this direcoty into your [PATH variable](https://en.wikipedia.org/wiki/PATH_(variable)): 
	```bash
	export PATH=$PATH:/home/erhard/Programs/Gedi/Gedi_1.0.6
	gedi -e Version

# Java 15
Since java 15, the Nashorn engine is not part of the JDK anymore (but is required for Gedi). Nashorn can be installed from [here](https://github.com/openjdk/nashorn). Build the jar file as described there, and copy it into the `lib` folder of gedi!