<h2>https://declare-ton-morveux.herokuapp.com/</h2>

<table>
    <thead>
        <tr>
            <th colspan="4">Authentication endpoints</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>Endpoint</th>
            <th>Method</th>
            <th>Header</th>
            <th>Body</th>
            <th>Response</th>
        </tr>
        <tr>
            <td>/authenticate </td>
            <td>POST</td>
            <td></td>
            <td>{username : string, password : string}</td>
            <td>{token : string}</td>
        </tr>
        <tr>
            <td>/register</td>
            <td>POST</td>
            <td></td>
            <td>{username : string, password : string, email : string} </td>
            <td>{token : string}</td>
        </tr>
        <tr>
            <td>/isAuthenticated</td>
            <td>GET</td>
            <td></td>
            <td></td>
            <td>boolean</td>
        </tr>
    </tbody>
</table>

<br/>
<br/>

<table>
    <thead>
        <tr>
            <th colspan="4">School endpoints</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>Endpoint</th>
            <th>Method</th>
            <th>Header</th>
            <th>Body</th>
            <th>Response</th>
        </tr>
        <tr>
            <td>/api/schools</td>
            <td>GET</td>
            <td></td>
            <td></td>
            <td>[{id : int, name : string, children : array }, ...]</td>
        </tr>
        <tr>
            <td>/api/schools/{id}</td>
            <td>GET</td>
            <td></td>
            <td> </td>
            <td>{id : int, name : string, children : array }</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">Child endpoints</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>Endpoint</th>
            <th>Method</th>
            <th>Header</th>
            <th>Body</th>
            <th>Response</th>
        </tr>
        <tr>
            <td>/api/children</td>
            <td>POST</td>
            <td></td>
            <td>{firstName : string, lastName : string, school : {id : int} }</td>
            <td>{firstName : string, lastName : string, school : {id : int} }</td>
        </tr>
        <tr>
            <td>/api/children/parent/{parentId}</td>
            <td>GET</td>
            <td></td>
            <td></td>
            <td>[ {id : int, firstName : string, lastName : string, parent : ParentObj , school : SchoolObj } ]</td>
        </tr>
        <tr>
            <td>/api/children/sick</td>
            <td>GET</td>
            <td></td>
            <td></td>
            <td>{contagious : int, sick : int, nonContagious : int}</td>
        </tr>
<tr>
<td>/api/children/countIsSickBySchool/{schoolId}</td>
<td>GET</td>
<td></td>
<td></td>
<td>int</td>
</tr>

<tr>
<td>/api/children/countIsSickAndIsContagiousBySchool/{schoolId}</td>
<td>GET</td>
<td></td>
<td></td>
<td>int</td>
</tr>

<tr>
<td>/api/children/{id}</td>
<td>PUT</td>
<td></td>
<td>{id : int, firstName : string, lastName : string, parent : { id : int }, school : {id : int} }</td>
<td>{id : int, firstName : string, lastName : string, parent : { id : int }, school : {id : int} }</td>
</tr>

    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">Parents endpoints</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>Endpoint</th>
            <th>Method</th>
            <th>Header</th>
            <th>Body</th>
            <th>Response</th>
        </tr>
        <tr>
            <td>/api/parents/me</td>
            <td>GET</td>
            <td></td>
            <td></td>
            <td>{id : int, username : string, email : string}</td>
        </tr>
    </tbody>
</table>