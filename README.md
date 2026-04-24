## MassTransit Implementation 




1. Open Terminal and Go to your preferred directory and make a folder for your project solution
    ```
    mkdir MassTransitDocumentationGuidance
    cd MassTransitDocumentationGuidance
    mkdir src
    cd src
    ```
2. Create a blank solution with name **MassTransitDocumentationGuidance**
    ```
    dotnet new sln -n MassTransitDocumentationGuidance
    ```
3. Create a class library project in the solution
    ```
    dotnet new classlib -o ./src/MyProject.Contracts
    ```
4. Add the project into the solution 
    ```
    dotnet sln add MyProject.Contracts
    ```
5. Go to root directory and Create a gitignore file in the solution
    ```
    cd ..
    dotnet new gitignore
    ```
6. Create a readme.md file 
    ```
    touch README.md 
    ```
7. Now open the solution in visual studio code
    ```
    code .
    ```
8. 


#### Reference: 
- https://masstransit.massient.com/guides/message-contract