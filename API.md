## Users

<table>
  <tr font="bold">
    <th>Method</th>
    <th>Route</th>
    <th>Params</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>GET</td>
    <td>/users/</td>
    <td>none</td>
    <td>returns all users</td>
  </tr>
</table>
<table>
  <tr font="bold">
    <th>Method</th>
    <th>Route</th>
    <th>Params</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>GET</td>
    <td>/users/:username</td>
    <td>username</td>
    <td>returns user if exists</td>
  </tr>
</table>

<table>
  <tr font="bold">
    <th>Method</th>
    <th>Route</th>
    <th>Params</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>POST</td>
    <td>/users/</td>
    <td>User</td>
    <td>creates a new user</td>
  </tr>
</table>

<table>
  <tr font="bold">
    <th>Method</th>
    <th>Route</th>
    <th>Params</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>POST</td>
    <td>/users/login</td>
    <td>username, password</td>
    <td>checks user credentials to log in</td>
  </tr>
</table>

<table>
  <tr font="bold">
    <th>Method</th>
    <th>Route</th>
    <th>Params</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>/users/:username</td>
    <td>username</td>
    <td>deletes a user</td>
  </tr>
</table>
