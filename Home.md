Welcome to the MVoovies XDemo wiki!

This will serve as a guide to installing and running the MVoovies application. You should be up and running within 10 minutes.

# Installation

## Getting Started

### Dependencies 
* Node.js - Click [here](https://nodejs.org/en/) and install the necessary version for your machine

### Running the Server Locally
1. Clone [this](https://github.com/Chimer2017/xdemo) repo
2. `npm install` to install all required packages and modules for the application
3. `npm start` to the local server
4. Navigate to [localhost:5555](http://localhost:5555/)
5. Input the port number of the MultiValue Integration Server when prompted

### Application Structure
* app.js - The entry point to our application. This file defines our express server. It also requires the routes and models we'll be using in the application.
* routes/ - This folder contains the route definitions for our API.
* assets/ - This folder contains CSS, JS, images, and Bootstrap necessary for the application
* views/ - This folder contains all the rendered screens and UI components(also known as mixins) 

### Authentication

## NEEDS TO BE HANDLED

### Elements of Application that Communicate with MVIS
1. The main table renders data from MVIS
2. Filters - each of the filters when clicked sends a specific request to MVIS asking for a filtered data collection. In the case multiple filters are selected, a multiple query MVIS request is built on the front end and then sent to MVIS.
3. Movie Information Panel - when selecting a movie from the main table, a request to MVIS is made asking for specific movie information.










