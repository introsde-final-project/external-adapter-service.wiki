# External Adapter Service
This service is based on RESTful APIs to design and implement a Client and Server architecture. 
### Structure

In the root file there are following files and folders.

#### Source Folder (src)

Possess source code files utilized in this application.

#### ExternalService

This folder consists two major files:

`FoodRecommendation.java`

Sends request to the external service which is [Edamam - Eat Better!](https://www.edamam.com/) and obtains various information about the food our system is looking for. Our application supplies `foodType` which could be `high-protein`, `low-carb`, `balanced`, `low-fat`, `low-fat-abs` and so on and obtains the food and the associated information like `recipe`, `ingredients`, `healthLabels` and many more from the external service in `JSON` format.

`Quote.java`

Sends request to the external service which is [Quotes On Design](http://quotesondesign.com/) and obtains various daily quotes on `JSON` format.

#### Resources

Consists of the java classes which are responsible to implement the API requests sent by the client applications. It mainly consists of `FoodRecommResource.java` and `QuoteResource.java`.


#### Documentation

Consists API Documentation files.

#### App.java

Responsible to establish server.

#### ApplicationConfig.java

Configures the application.

#### ExceptionListener.java

Used for Exception Handling.

#### WebContent

Consists the files that are required for setup.

`web.xml`

Required to set up server.

#### Procfile

Required to run command in Heroku.

#### App.json

Consists Heroku setups.

#### build.xml

It is a low-level mechanism to package. It compiles and archives source code into a single `jar` file.

#### ivy.xml

Contains description of the dependencies of a module, its published artifacts and its configurations.

#### food-recomm.log

Logs the `JSON` output acquired from the external food recommendation service by our application by hitting API request.

#### quotation.log

Logs the `JSON` output acquired from the external daily quote service by our application by hitting API request.

### Supported API Requests

`Request #1: GET /quote`

Gives daily quote in `JSON` format.

`Request #2: GET /foodrecomm`

Gives food recommendation in `JSON` format.


### Program Execution

#### To Execute Server:

1. Open the terminal.

2. Go to the root directory of the program.

3. Run `ant start`.

#### To View API Documentation:

1. Go to the folder named `Documentation`.

2. Run `index.html`.



