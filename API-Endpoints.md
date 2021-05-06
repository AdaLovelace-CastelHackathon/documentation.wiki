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