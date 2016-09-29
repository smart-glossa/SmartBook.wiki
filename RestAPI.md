SmartBook REST API :
 
 
User/Admin :
    
      Operations:
 
 
 
URL use of operation number
        operation Name
 
                         
                               1
             
              AddUser/Admin
                   
                               2
 
              UpdateUser
            
                               3
             
               deleteUser
              
                               4                     
       
              getOne Employee/Admin
       
                               5
 
              getEmployee only/Admin
                              
                               6
       
               getAllEmployees
               
                              7
 
               loginEmployee/Admin          
                              8
 
               forget password
 
 
example URL  :http://localhost:8080/SmartBook/user?mode=2&userId=3&Name=selvi&type=employee
 
 
 
 
 
 
SmartBook :your Apache webapps folder Name
 
user  :xml link name
 
Textbox ID  :
 
userId(database auto_increment)
 
Name , type
 
 
 
 
 
         Operation
                                   Request
        Response
 
 
 
         Adduser
 http://localhost:8080/SmartBook/user?mode=1&Name=selvi&dob=31-02-1991%2023:21:11&userName=saravanan&pass=54&type=employee
Output:
S:
{"status":1}
 
{"Name":selvi}
F:
F:
{"message":"Parse  Error Occurs","status":0}
 
{"message":"SQL  Error Occurs","status":0}
 
{"message":"NullPointer  Exception","status":0}
 
{"message":"Access  denied for user 'root'@'localhost' (using password: NO)"  {"Status":0}
 
{"message":"JSON  Exception","status":0}
 
 
 
updateUser
http://localhost:8080/SmartBook/user?mode=2&userId=3&Name=selvi&type=employee
 
Output:
S:
{"status":1}
 
F:
F:
{"message":"Parse  Error Occurs","status":0}
 
{"message":"SQL  Error Occurs","status":0}
 
{"message":"NullPointer  Exception","status":0}
 
{"message":"Access  denied for user 'root'@'localhost' (using password: NO)"  {"Status":0}
 
{"message":"JSON  Exception","status":0}
 
 
 
Deleteuser
 
http://localhost:8080/SmartBook/user?mode=3&userName=kumar
 
 Output:
S:
{"status":1}
 
F:
F:
{"message":"Parse  Error Occurs","status":0}
 
{"message":"SQL  Error Occurs","status":0}
 
{"message":"NullPointer  Exception","status":0}
 
{"message":"Access  denied for user 'root'@'localhost' (using password: NO)"  {"Status":0}
 
{"message":"JSON  Exception","status":0}
 
 
 
 
getOne Employee/Admin
 
http://localhost:8080/SmartBook/user?mode=4&userName=kumar
 
Output:
S:
{"password":"null","userName":"kumar","type":"admin","userId":1,"status":1,"Name":"satish"}
 
F:
F:
{"message":"Parse  Error Occurs","status":0}
 
{"message":"SQL  Error Occurs","status":0}
 
{"message":"NullPointer  Exception","status":0}
 
{"message":"Access  denied for user 'root'@'localhost' (using password: NO)"  {"Status":0}
 
{"message":"JSON  Exception","status":0}
 
 
 
getEmployee only/Admin
 
 
http://localhost:8080/SmartBook/user?mode=5&type=admin
 
Output:
S:
{"password":"null","userName":"venkat","type":"admin","userId":1,"status":1,"Name":"satish"}
{"password":"null","userName":"kumar","type":"admin","userId":2,"status":1,"Name":"mass"}
 
F:
F:
{"message":"Parse  Error Occurs","status":0}
 
{"message":"SQL  Error Occurs","status":0}
 
{"message":"NullPointer  Exception","status":0}
 
{"message":"Access  denied for user 'root'@'localhost' (using password: NO)"  {"Status":0}
 
{"message":"JSON  Exception","status":0}
 
 
 
 
 
  getAllEmployees
 
 
 
 
 
http://localhost:8080/SmartBook/user?mode=6
 
Output:
S:
{"password":"null","userName":"venkat","type":"admin","userId":1,"status":1,"Name":"satish"}
{"password":"129","userName":"kumar","type":"admin","userId":2,"status":1,"Name":"mass"}
{"password":"009","userName":"selvi","type":"employee","userId":2,"status":1,"Name":"jus"}
 
 
F:
F:
{"message":"Parse  Error Occurs","status":0}
 
{"message":"SQL  Error Occurs","status":0}
 
{"message":"NullPointer  Exception","status":0}
 
{"message":"Access  denied for user 'root'@'localhost' (using password: NO)"  {"Status":0}
 
{"message":"JSON  Exception","status":0}
 
   login
http://localhost:8080/SmartBook/user?mode=7&userName=kumar&pass=009
S:
{"status":1}
{"userName":"kumar"}
 
 
F:
{"message":"Invalid UserName/password"}
F:
{"message":"Parse  Error Occurs","status":0}
 
{"message":"SQL  Error Occurs","status":0}
 
{"message":"NullPointer  Exception","status":0}
 
{"message":"Access  denied for user 'root'@'localhost' (using password: NO)"  {"Status":0}
 
{"message":"JSON  Exception","status":0}
 
 
 
forget
     http://localhost:8080/SmartBook/user?mode=7&userName=kumar&pass=010
S:
{"status":1}
{"userName":"kumar"}
 
 
F:
{"message":"Invalid userName/password"}
F:
{"message":"Parse  Error Occurs","status":0}
 
{"message":"SQL  Error Occurs","status":0}
 
{"message":"NullPointer  Exception","status":0}
 
{"message":"Access  denied for user 'root'@'localhost' (using password: NO)"  {"Status":0}
 
{"message":"JSON  Exception","status":0}
 
 
 
Database:
 
Database name :smartbook
 
               Create table user (userId BIGINT NOT NULL AUTO_INCREMENT,Name varchar(200),dob varchar(50),
userName varchar(50),pass varchar(50),imageId  int(50)NOT NULL,type varchar(50), UNIQUE(userName),
primary key(userId),KEY user_FK(imageId),
  CONSTRAINT user_FK FOREIGN KEY (imageId) REFERENCES image(imageId) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
 
 
Project:
 
 
         Operation
                                   Request
        Response
 
 
 
         Addproject
http://localhost:8080/SmartBook/projects?operation=1&ptitle=kgrjjkjhgkhegkj&dis=fhkhgjkjhw&date=21-04-2017&status=wefufihkjhfw
 
Output:
S:
{"status":1}
 
F:
F:
{"message":"Parse  Error Occurs","status":0}
 
{"message":"SQL  Error Occurs","status":0}
 
{"message":"NullPointer  Exception","status":0}
 
{"message":"Access  denied for user 'root'@'localhost' (using password: NO)" {"Status":0}
 
{"message":"JSON  Exception","status":0}
 
 
 
updateproject
http://localhost:8080/SmartBook/projects?operation=2&projectId=1&ptitle=kjhjfhbkjhd&dis=kfhjkk&date=12-01-2122&status=dsjvhjhsjhsdv
 
Output:
S:
{"status":1}
 
F:
F:
{"message":"Parse  Error Occurs","status":0}
 
{"message":"SQL  Error Occurs","status":0}
 
{"message":"NullPointer  Exception","status":0}
 
{"message":"Access  denied for user 'root'@'localhost' (using password: NO)"  {"Status":0}
 
{"message":"JSON  Exception","status":0}
 
 
 
getOneproject
http://localhost:8080/SmartBook/projects?operation=3&projectId=1
 
Output:
S:
{"Status":1,"pdate":"12-01-2122","ptitle":"kjhjfhbkjhd","projectId":1,"dis":"kfhjkk","status":"dsjvhjhsjhsdv"}
 
 
 
F:
F:
{"message":"Parse  Error Occurs","status":0}
 
{"message":"SQL  Error Occurs","status":0}
 
{"message":"NullPointer  Exception","status":0}
 
{"message":"Access  denied for user 'root'@'localhost' (using password: NO)"  {"Status":0}
 
{"message":"JSON  Exception","status":0}
 
getAllproject
http://localhost:8080/SmartBook/user?mode=4
 
Output:
S:
{"Status":1,"pdate":"12-01-2122","ptitle":"kjhjfhbkjhd","projectId":1,"dis":"kfhjkk","status":"dsjvhjhsjhsdv"} 
{"Status":1,"pdate":"12-01-2121","ptitle":"ioiuoiuoiacu","projectId":2,"dis":"iouvsiouvi","status":"dsaalakjlajv"}
{"Status":1,"pdate":"12-01-2003","ptitle":"iufyuyfuify","projectId":3,"dis":"eufoufo","status":"dsjvhvhjkhsjkvhkv"}
 
F:
F:
{"message":"Parse  Error Occurs","status":0}
 
{"message":"SQL  Error Occurs","status":0}
 
{"message":"NullPointer  Exception","status":0}
 
{"message":"Access  denied for user 'root'@'localhost' (using password: NO)"  {"Status":0}
 
{"message":"JSON  Exception","status":0}
 
 
database:
 
 
database Name :smartbook:
 
 
    CREATE TABLE projects (
  projectId bigint(20) NOT NULL auto_increment,
  ptitle varchar(200) default NULL,
  dis varchar(200) default NULL,
commandId BIGINT NOT NULL,
userId BIGINT NOT NULL,
issusId BIGINT NOT NULL,
pdate varchar(200) default NULL,
status varchar(200) default NULL,
  PRIMARY KEY  (`projectId`),
   KEY projects_FK(commandId),
  CONSTRAINT projects_FK FOREIGN KEY (commandId) REFERENCES command(commandId) ON DELETE CASCADE,
KEY projects_FKS(userId),
  CONSTRAINT projects_FKS FOREIGN KEY (userId) REFERENCES user(userId) ON DELETE CASCADE,
KEY project_FKX(issusId),
  CONSTRAINT projects_FKX FOREIGN KEY (issusId) REFERENCES issuscommand(issusId) ON DELETE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=7 DEFAULT CHARSET=utf8
 
 
 
 