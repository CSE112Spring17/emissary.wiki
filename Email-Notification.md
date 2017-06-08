## Email reminder    
Upon creating a successful appointment on appointments.html, client/assets/native/js/appointments.js sends an ajax call from updateApptList that invokes the create function in server/routes/appointment/appointment.controller.js. In this create function, I added a method call to Email.notifyAppointment (which exists in server/notification/email.js), that constructs a message body from the passed parameters, and sends an email.

## Implementation
The implemntation is in server/notification/email.js. Takes as paramaters, string values (originally as JSON values) fname, lname, company_id, date and email. Returns 'error' and logs the error to the console when mail is unsuccessfully sent. Otherwise, returns 'Message sent' and logs the messageId and response to the console when mail is successfully sent.

    exports.sendEmail = function(patientName, employees, done) {
      if(employees === null || (employees.length <= 0)) {
        if(done) return done();
      }
      var len = employees.length;
      var callback = function(i) {
        return function(error, info){
          if(error){
            console.log(error);
            console.log("Error occurred sending email");
            //res.json({message: "Error occurred sending email"});
          }else{
            console.log("Email was sent.");
            //res.json({message : "Email was sent." });
          }
          if(done && len-1 === i) return done();
        };
      };
    ...
        // send mail with defined transport object
      transporter.sendMail(mailOptions, callback(index));
    }

Here is the JSON data structure.
      
    var mailOptions = {
      from: "Robo Betty <testcse112@gmail.com>", // sender address
      to: employees[index].email, // list of receivers
      subject: "Patient " + patientName + " is ready", // Subject line
      text: "Your visitorList " + patientName + " is here.", // plaintext body
      html: "<b>Your visitorList " + patientName + " is here.</b>" // html body
    };
