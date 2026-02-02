# GEO based Data Warehouse


**Author:** Simon Reuter

## Project Description

This project aims to create a Data Warehouse for datasets similar to those found on the Gene Expression Omnibus (GEO).
It is a simple full-stack application built with a MySQL Database, an Express Backend, REST API and a Vue Frontend

### Data organization

The organization of the tables is based on the [GEO overview](https://www.ncbi.nlm.nih.gov/geo/info/overview.html).
Some tables have been split into two for easier handling: Platform, Samples and Profiles have been split in this way.
The following graphic shows how these tables are organized:

![alt text](diagram.png)

## Starting Guide

As the application makes use of three Docker container it is imperative that Docker in installed and working properly.
Make sure Docker works on your machine and the Docker daemon is running before attempting to start this application.

1) unpack the gzipped tar archive with the following command:

```bash
tar xvzf filename.tar.gz
```

2) go into the directory that was just created by unpacking the archive:

```bash
cd filename
```

3) now you should be in the correct directory, if you see the file _docker-compose.yml_ you are at the right location.

4) build the Docker container by using the following command

```bash
docker compose up --build
```

5) wait until the build is complete, this can take a while

6) open a browser of your choice and go to this location: localhost:8080

7) after exploring the Database, close the tab and power down the containers with

```bash
docker compose down
```

8) after the inital build in step 6 the application can be restarted with this command:

```bash
docker compose up
```

## Software architecture

The application is split into three main parts, each of them running in its own Docker container.

### 1. Database

The MySQL Database runs in its own container and has its own attached volume. This volume is used to persist the Data put into the database even when the Docker container itself is powered down.
The data organization is shown above in the chapter _Project Description_.


### 2. Server

The second container contains the server and communicates with the other two containers. The server has routes for the CRUD functions as well as the relationships of the data model and some additional routes that simplify the frontend as no larger subsetting has to take place there. The ORM classes functions are called by the server who in turn call the StorageHandlers functions which is responsible for the communication with the first Docker container and therefor with the DB.
The ORM classes and the StorageHandler have clearly tasks: the ORM classes have functions for the servers routes and are primarily there to validate all incoming requests from the server, while the StorageHandlers only purpose is the communication with the DB. This way a clear separation of concern is achieved.

### 3. Frontend

The frontend is defined with Vue JS, again in its own container, the Vue SFCs import api.js which is essentially an API service layer for the frontend which makes use of Axios to have one reusable HTTP client.
Here each Single File Component (SFC) defines one major part / functionality of the application.

**App.vue**

This is the main / root component that acts as the "anchor" for the other components

**AppHeader.vue**

As the name suggests this component defines the header of the application with the Impressum, Header and search bar

**Home.vue**

This component defines the starting page of the application, here the five entry types are shown with the five corresponding buttons to view each type of entry.

**EntityList.vue**

After pressing one of the buttons shown by _Home.vue_ this component shows a list (paginated) of the entries of the selected type here the component _EntityItem.vue_ is engaged to display the different entries. Three action buttons for each entry are active: "view" to get a more detailed view of the entry, showing all fields (like the master-detail view demands it), "edit" opens a form that lets the user change the values of every field of the entry, "delete" seeks confirmation by the user before deleting an entry.
Additionally the user can use the "create" button at the top of the list to make a new entry.

**EntityItem**

This small component represents the different entries / items of one of the five types in the _EntityList.vue_ component.

**EntityForm.vue**

This component is engaged in two scenarios: when a new entry is created and when an existing entry is edited. In the first case this component provides an empty form which the user may fill. In the second scenario the very same form is shown with the fields already filled and the user can then make changes how he / she desires.

**EntityDetailView**

This component is engaged when the "view" button is clicked and presents all fields of an entry, complete with its associated table should the entry have one.

**Impressum.vue**

This component shows the impressum if the button for it is clicked.


## Navigating the App

After starting the application the user arrives at the Home page, here large buttons for the five main types (Platform, Samples, Series, Dataset and Profile) are shown, as well as the search bar and a button to open the impressum.

The user can click one of the five buttons to view a paginated list of all entries of that same type. Here the user can either create, edit, view or delete entries using the buttons of the same name for each of these operations.

The search bar at the top only works with IDs, searching by an organism will NOT work.
Next to the search bar the impressum can be opened to find contact data about the applications creator.


## closing report

The closing report (Hausarbeit) can be found in the main directory of the submitted archive next to this readme. The .tex files to compile the closing report are located in the directory "paper".



