# Welcome to the meshup_app wiki!

The project objective is to create a meshup app that publishing Co2 emmisions data of developing and developed courtries and its analysis.We build the app using flask, mongodb and javascript.

## Features
* the app runs on flask
* data sourcing from mutiple open source database and store in mongodb
* user may search data and analysis output as data meshup result
* data visualisation and interactive interface supported 

## Directory Structure

~/meshUpApp

    |-- run.py
    |-- config.py
    |__ /api
    |__ /test
    |__ /env             # Virtual Environment
    |__ /app             # Our Application Module
         |-- __init__.py
         |__ /templates
         |__ /static


## Design approaches
### app
app contains user interactive interface for data representation methods and has connections with api.

### api

RESTful api designed.

### Templates
contains all the frontend applied bootstrap, jinjia, javascript, bokeh.  

### Extensions

possible extensions would published here.

### Config

the app fiels config in one directory.


### Tests
The tests directory is to implement tests of api and app. 


 