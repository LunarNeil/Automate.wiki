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
  var Leader = namedValues.Contact[0];
  var School = namedValues.Organization[0];  
  var GuestEmail = namedValues.Email[0];
  var EventDate = namedValues.Date[0];
  var EventStart = namedValues.Showtime[0];
  var Program = namedValues.Program[0];
  var LunchPlan = namedValues.Lunch[0];
  var Employee = namedValues.LogIn[0];
  var Requests = namedValues.Requests[0];
  var Size = namedValues.Size[0];
  var Timestamp = namedValues.Timestamp[0];
  var Grade = namedValues.Age[0];
  var Phone = namedValues.Phone[0];
  var Recipients = "cernanspacereservations@gmail.com,"; 
  //var Recipients = "cernanspacereservations@gmail.com," + GuestEmail; 
  

 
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
                 "Program: "+ Program + ", " + Grade + String.fromCharCode(13) +
             	"Contact: "+ Leader + " - " + GuestEmail + " - " + Phone + String.fromCharCode(13) +
             	"Size: " + Size, location: "Cernan Earth and Space Center", guests: GuestEmail};
  
  // Enter date and time info onto a calendar event,

     var cal = CalendarApp.getCalendarsByName('Official')[0]; 
     var event = cal.createEvent( Title, 
                                 new Date( EventDate + " " + startHour ), 
                                 new Date( EventDate + " " + endHour ), 
                                 options);

  


   
  //-------------------------------------------
  // ** Email that goes to everyone!
  
  MailApp.sendEmail({
  name: "Cernan Earth and Space Center",
  to: Recipients,
  subject: "Planetarium Show Reservation for "+ School + ": " + Program,
  htmlBody: "<html><img src='http://www.triton.edu/uploadedImages/Content/Resources_and_Services/Cernan_Space_Center/Cernan_Space_Center_Banner.jpg?n=1621'><br>" +
	"<z1 'style=color:rgb(0,0,0);font-size:8px'>" +
    "Thank you for choosing the Cernan Earth and Space Center for your destination.<br><br>" +
    "Please review this confirmation carefully.<br><br>" +
    "Make sure all the details are correct and familiarize yourself with our payment and cancellation policies.<br><br>" +
    " --------------------------<br>" +
    "Organization: " + School + "<br>" +
	"Contact Person: " + Leader + " (" + GuestEmail + ")" + "<br>" +
	"Date: " + EventDate + "<br>" +
    "Time: " + EventStart + "<br>" +
    "Program: " + Program + "<br>" +
    "Number Attending: " + Size + "<br>" +
    " --------------------------<br>" +
    "Special Requests: " + Requests + "<br>" +
    " --------------------------<br>" +
    "Lunch Plans: " + LunchPlan + "<br>" +
    " --------------------------<br>" +
    "Reservation taken by " + Employee + " on " + Timestamp + "<br><br>" +
    "Payment Details:" + "<br>" +
    "There is a $50 MINIMUM fee for each program regardless of number of viewers in your group." + "<br>" +
    "One chaperone or adult teacher is admitted free for every 10 viewers IF paying in bulk." + "<br>" +
    "Payment is due on the day of your visit unless arrangements have been made in advance." + "<br>" +
    "Make checks payable to Triton College. Visa, Mastercard, American Express, and cash all accepted." + "<br><br>" +
    "Show Cancellation Fee:" + "<br>" +
    "Groups who fail to show or who cancel their reservations less than two weeks before their scheduled visit may be required to pay a cancellation fee of $20 (for smaller groups) or $0.75 per reserved seat per canceled show (for larger groups). Exceptions to this policy include instances of extreme weather, transportation failures, and similar unavoidable consequences. Re-booking and attendance a re-scheduled program will waive the cancellation fee." + "<br><br>" +
    "Before your visit:" + "<br>" +
    "Very important!  Notify us immediately if the number of people in your group increases or decreases. The planetarium only seats 93 people." + "<br>" +
    "Please let us know in advance if you have any students who need special accomodations." + "<br>" +
    "Plan for a full hour in the Planetarium to allow for answering questions and other fun activities." + "<br>" +
    "On the Date of your Visit:" + "<br><br>" +
    "Bring this confirmation with you on the day of your visit." + "<br>" +
    "Let us know when you check in and pay if your group will be shopping in the Star Store." + "<br>" +
    "If you are bringing lunches with you, pack them in large boxes or containers for easier transport and so they can be stored in the office during your program." + "<br>" +
    "Teachers get 25% off any gift shop purchase made on the day of your visit (except for autographed books)." + "<br><br>" +
    "We look forward to seeing you soon at the Cernan Earth and Space Center!" + "<br>" +
    "Out of this World -- In Your Neighborhood!" + "<br>" +
    "</z1></html>",
               	});
                                   	}