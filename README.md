# github-api-postman-assignment

GitHub Gists API Automation

This repository provides a collection of Postman collections showing how to automate the entire CRUD cycle. Environment variables and test scripts are used to pass information from one Postman request to another, including saving the resource's ID after the resource is created so that the URI can be used in future CRUD requests.

Each request has assertions for the correct status codes and an accurate response body, ensuring data is not corrupted during the entire automation workflow. The project consists of the exported Postman collection, an exported environment file template, and a final report documenting the successful run of Postman collections with the Collection Runner. To use the project, import the two JSON files attached in this project and set the auth_token variable with a valid GitHub Personal Access Token.
