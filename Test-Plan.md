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
    <tr>
      <td>TC004</td>
      <td>Create new patient card</td>
      <td>User is on the registration of a new patient.</td>
      <td>
        <ol>
          <li>User fill in the required fields.</li>
          <li>The system will search the given id.</li>
          <li>In case the id is the new user could continue.</li>
          <li>The patient data saving in the database.</li>
        </ol>
      </td>
      <td>Patient details.</td>
      <td>New patient was listed in the system</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>TC005</td>
      <td>Try to create a new patient card for an existing patient</td>
      <td>User is on the registration of a new patient.</td>
      <td>
        <ol>
          <li>User fill in the required fields.</li>
          <li>The system looks for the id on the patient list.</li>
          <li>The system will deny the registration.</li>
        </ol>
      </td>
      <td>Patient details of an existing patient.</td>
      <td>The system catches the problem and sends an error message.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>TC006</td>
      <td>User tries to register for Sunday clinic</td>
      <td>User is on the clinic booking page.</td>
      <td>
        <ol>
          <li>User fill in the required fields.</li>
          <li>The user selects the date and hour.</li>
          <li>The system looks in the DB.</li>
          <li>If there are 4 patients at the same time it disable this hour.</li>
        </ol>
      </td>
      <td>Patient ID, time, hour in the day.</td>
      <td>The system will make the appointment if possible.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>TC007</td>
      <td>User permissions.</td>
      <td>The user is registered in the system.</td>
      <td>
        <ol>
          <li>User logged in to the system.</li>
          <li>After the login page he was directed to the navBar page.</li>
          <li>In the navBar page he sees only what he allowed.</li>
        </ol>
      </td>
      <td>Login information.</td>
      <td>User sees only what his permission level allowed.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>TC008</td>
      <td>Registed for the Sunday clinic by status</td>
      <td>Patient is listed in the system</td>
      <td>
        <ol>
          <li>User tries to register the patient to the Sunday clinic.</li>
          <li>The system checks the status of this patient.</li>
          <li>If the patient is not in "not in care" status, he can register.</li>
          <li>Otherwise the request is denied.</li>
        </ol>
      </td>
      <td>Patient ID, time, hour in the day.</td>
      <td>The patient will have an appointment only if his status is "not in care"</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>TC009</td>
      <td>Apointment list display</td>
      <td>Apointments were scheduled. </td>
      <td>
        <ol>
          <li>The admin logged in to the website.</li>
          <li>Press on the appointment list on the navBar.</li>
          <li>See all the appointments that are listed.</li>
        </ol>
      </td>
      <td>Press on the appointment list on the navBar.</td>
      <td>Table with the appointments data</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>TC010</td>
      <td>Cancle appointment.</td>
      <td>An appointment was scheduled.</td>
      <td>
        <ol>
          <li>The user makes an appointment.</li>
          <li>Go to the cancelation page on the navbar.</li>
          <li>Choose the appointment he wants to cancel.</li>
          <li>Cancel the appointment.</li>
        </ol>
      </td>
      <td>Patient id.</td>
      <td>The appointment is canceled.</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>
