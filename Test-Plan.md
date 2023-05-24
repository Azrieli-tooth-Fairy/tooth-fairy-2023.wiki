Here were going to show our test plan.

<table>
  <thead>
    <tr>
      <th>Test Case ID</th>
      <th>Test Case Description</th>
      <th>Pre-Conditions</th>
      <th>Test Steps</th>
      <th>Test Data (inputs)</th>
      <th>Expected Result</th>
      <th>Actual Result</th>
      <th>Pass/Fail</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TC001</td>
      <td>Successful Registration</td>
      <td>User is on the registration page.</td>
      <td>
        <ol>
          <li>Enter valid user information in all required fields.</li>
          <li>Submit the registration form.</li>
          <li>Verify that the user is redirected to the login page.</li>
          <li>Attempt to log in using the registered credentials.</li>
        </ol>
      </td>
      <td>Valid user details (name, email, password)</td>
      <td>The user should be able to successfully register and log in using the registered credentials.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>TC002</td>
      <td>Registration with Invalid Email</td>
      <td>User is on the registration page.</td>
      <td>
        <ol>
          <li>Enter an invalid email address in the email field.</li>
          <li>Submit the registration form.</li>
        </ol>
      </td>
      <td>Invalid email address</td>
      <td>The system should display an error message indicating that the email address is invalid.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>TC003</td>
      <td>Registration to emergency clinic</td>
      <td>User is on the clinic booking page.</td>
      <td>
        <ol>
          <li>User fill in the required fields.</li>
          <li>The request was sent to the clinic manager for approval.</li>
          <li>Clinic manager approved the request.</li>
        </ol>
      </td>
      <td>Patient details.</td>
      <td>Clinic manager got a request mail and approved the request.</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>
