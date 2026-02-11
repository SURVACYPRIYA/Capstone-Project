### Backend development
server.js is entry point of backend

1. Create git repo
    git init

2. Add .gitignore file

3. Create .env file for environment variables and Read data from .env with "dotenv" module
                                                                npm i dotenv

4. Generate package.json(intiliazes a node.js project creating default package.json file)
    npm init -y(-y=>yes to all default options)(init=>creates package.json file)

5. Create express app (is a node.js framework used to build backend servers and REST apis easily-like routing,middlewares,handle req & res,REST api)(it runs on node.js server)(broswer->send reqs->express->sends res)
    npm i express

6. Connect to Database
    npm i mongoose

7. Add middlewares(body parser,err handling middlewares)

8. Design Schemas and create models

9. Design REST APIs for all resources

### func declaration vs function expression


### Registration & Login
10. Registration & Login in common for USER & AUTHOR. Create a seperate service to reuse

11. The Client wont send role. It just redirects to a specific API based on role selection. The hardcoded role assigned by API routes.





