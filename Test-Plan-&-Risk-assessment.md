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
      <td>
        <ol>
          <li>Enter valid user information in all required fields.</li>
          <li>Submit the registration form.</li>
          <li>Verify that the user is redirected to the login page.</li>
          <li>Attempt to log in using the registered credentials.</li>
        </ol>
      </td>
      <td>The user should be able to successfully register and log in using the registered credentials.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>TC002</td>
      <td>Registration with Invalid Email</td>
      <td>
        <ol>
          <li>Enter an invalid email address in the email field.</li>
          <li>Submit the registration form.</li>
        </ol>
      </td>
      <td>The system should display an error message indicating that the email address is invalid.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>TC003</td>
      <td>Registration with Password Mismatch</td>
      <td>
        <ol>
          <li>Enter a password in the password field.</li>
          <li>Enter a different password in the confirm password field.</li>
          <li>Submit the registration form.</li>
        </ol>
      </td>
      <td>The system should display an error message indicating that the passwords do not match.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>TC004</td>
      <td>Registration with Existing Email</td>
      <td>
        <ol>
          <li>Enter an email address that is already registered in the email field.</li>
          <li>Submit the registration form.</li>
        </ol>
      </td>
      <td>The system should display an error message indicating that the email address is already in use.</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>
