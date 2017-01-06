Welcome to the Automate wiki!

[[Message Body]]

function OnFormSubmit(e) {
  createEvent_ ( e.namedValues );
  }






function createEvent_ ( namedValues ) {
  //-------------------------------------------
  // ** LOADS local variables with client data from form. (Note: This could be done inline but I find this helps troubleshoot later.)
  // ** Notice titles can change here if you wish: I’m loading the Variable ‘Leader’ with the client entered ‘Name’ field.
  // ** From this point forward use the VAR names.
  var Leader = namedValues.Name[0];
  var School = namedValues.School[0];  
  var GuestEmail = namedValues.Email[0];
  var EventDate = namedValues.Date[0];
  var EventStart = namedValues.Showtime[0];
  var Program = namedValues.Program[0];
  var Timestamp = namedValues.Timestamp[0];
  var Recipients = "cernanspacereservations@gmail.com," + GuestEmail;
 
  //-------------------------------------------
  // ** Creates the Start and End dates from the form input to make the Calendar Event.
  // ** Google calendar must have it’s values in a particular format, this code set that up
  // see below: Default for us is 1 hour events (if you want to change)
  // NOTE: Events that span midnight WILL create incorrect events.
  // Form Date picker format = 10/23/2014
  // Form Time picker format = 6:00:00 PM
  // Form DateTime picker format = 10/24/2014 18:00:00
 
  //var StartDateTime = new Date(EventDate + " " + EventStart);
  //var Minute = Utilities.formatDate( StartDateTime, SpreadsheetApp.getActive().getSpreadsheetTimeZone(), "mm");  //America/Chicago
  //var StartHour = Utilities.formatDate( StartDateTime, SpreadsheetApp.getActive().getSpreadsheetTimeZone(), "HH");
  //var EndHour = parseInt(StartHour,10) +1; // Default for us is 1 hour events
  //var EndDateTime = new Date(StartDateTime);
  //EndDateTime.setHours(EndHour,Minute,0,0);
  
 
  // Convert standard time to military time (12:30 a.m. --> 00:30:00)
  
  if(EventStart == "Other"){
    EventStart = "12:00 a.m."
  }
  var tString = EventStart;
  var time = tString.match(/(\d+):(\d+) (\w)/);
  var hours = Number(time[1]);
  var minutes = Number(time[2]);
  var meridian = time[3].toLowerCase();

  if (meridian == 'p' && hours < 12) {
      hours = hours + 12;
    }
  else if (meridian == 'a' && hours == 12) {
      hours = hours - 12;
    }
 
  var mtime = [hours, minutes];
  
  var h = mtime[0] + 1;
  var startHour = "" + mtime[0] + ":" + mtime[1] + ":00 CST" ;
  var endHour = "" + h + ":" + mtime[1] + ":00 CST";
  
  
  

    
  // ** Create an event on "Requests" calendar with invitees.
  //GENERAL FORMAT: cal.createEvent(eventTitle, eventStartTime,eventEndTime ,{description:eventDetails});
    
  var Title = Program + "-" + School
  var options = { description:
             	"Program: "+ Program + String.fromCharCode(13) +
             	"---------------------------" + String.fromCharCode(13) +
             	"Contact: "+ Leader + String.fromCharCode(13) +
             	"Request made: " + Timestamp, location: "Cernan Earth and Space Center", guests: GuestEmail};
  
  // Enter date and time info onto a calendar event,

     var cal = CalendarApp.getCalendarsByName('Pending')[0]; 
     var event = cal.createEvent( Title, 
                                 new Date( EventDate + " " + startHour ), 
                                 new Date( EventDate + " " + endHour ), 
                                 options);

  


  //-------------------------------------------
  // ** Email "Recipients" above (Director and Guest) the new program request.
 
  MailApp.sendEmail({
  name: "Planetarium",
  to: Recipients,
  subject: "New Show Request"+ Program,
  htmlBody: "<html><img src='http://www.triton.edu/uploadedImages/Content/Resources_and_Services/Cernan_Space_Center/Cernan_Space_Center_Banner.jpg?n=1621'><br>" +
	"<z1 'style=color:rgb(0,0,0);font-size:8px'>" +
	"Thank You " + Leader + ",<br><br>" +
	"Your program is not ready until you receive a confirmation.<br><br>" +
	"Please allow 3-5 days for this confirmation.<br>" +
	"You have made the following Program request:<br>" +
	" --------------------------<br>" +
	"Program: " + Program + "<br>" +
	"Date: " + EventDate + "<br>" +
	"Time: " + EventStart + "<br>" +
	" --------------------------<br>" +
	Leader + "<br>" +
	GuestEmail + "<br>" +
	" --------------------------<br>" +
	"Request made:" + Timestamp + "<br>" +
	"</z1></html>",
               	});
                                   	}
  