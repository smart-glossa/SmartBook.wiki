
<table> 

<tr>
<th> Operation </th> 
<th> Request </th>
<th> Response </th>
</tr> 

</table>
 Operation   | Request | Response
----|------|----
Addproject.|http://localhost:8080/smartBook/project?operation=1&ptitle=Welcometo%20smartglssa&dis=smart&date=13-10-2003&status=hello|Output: S:{"Status":1,"ptitle":"Welcometo smartglssa"}F: {"message":"Parse  Error Occurs","status":0}
Updateproject.|http://localhost:8080/smartBook/project?operation=2&projectId=1&ptitle=Welcometo&dis=smart&date=13-10-2003&status=hello|Output: S:{"Status":"updated"}F:{"message":"Parse  Error Occurs","status":0}
Getproject.|http://localhost:8080/smartBook/project?operation=3&projectId=1|Output:{"pdate":"13-10-2003","ptitle":"Welcometo","projectId":1,"status":"hello","dis":"smart"}F:{"message":"Parse  Error Occurs","status":0}
GetAllproject:|http://localhost:8080/smartBook/project?operation=4|Output: S:[{"Status":1,"pdate":"13-10-2003","ptitle":"Welcometo","projectId":1,"dis":"smart","status":"hello"}] F:{"message":"Parse  Error Occurs","status":0}
GetProjects.|http://localhost:8080/smartBook/project?operation=5|Output: S:[{"Status":1,"ptitle":"Welcometo"}]F:{"message":"Parse  Error Occurs","status":0}