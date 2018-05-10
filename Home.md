# Welcome to the meshup_app wiki!

The project objective is to create a meshup app that publishing Co2 emissions data of developing and developed countries and its analysis. We build the app using flask, MongoDB, and javascript.

## Features
* the app runs on flask
* data sourcing from multiple open source database and store in MongoDB
* user may search data and analysis output as data meshup result
* data visualization and interactive interface supported 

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

possible extensions would be published here.

### Config

the app fiels config in one directory.


### Tests
The tests directory is to implement tests of api and app. 

### Data sources
data sources would be published here


 