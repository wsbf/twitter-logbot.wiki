We should be able to complete this whole project in about 10 lines of code!  This will consist of one or two JQuery ajax calls made in the javascript at the bottom of logbook.php.  JQuery is a library for interacting with the elements in the webpage DOM.  AJAX (Asynchronous javascript and xml) lets you avoid redirects by passing parameters to a url instead of javascript function pararameters.  Specifying url: ‘/api/1/resource1’, is the same as passing ?url=/api/1/resource1, which is how you would pass these same parameters through a link.  

## Reference
**Example ajax call**

    $('.button1').on('click', function() {
        $.ajax({
            url: '/api/1/resource1',
            data: {
                value1: 'value1',
                value2: 'value2'
            },
           success: function (response) {
                $('.some_dom1').html(Handlebars.resource({items:response.items}));
            }
        });
    });

**Code Breakdown**

| code                             |  explanation                                 |
| -------------------------------- | -------------------------------------------- |
| $()                              | shortcut symbol for ajax.                    |
| $(‘.button1’)	                   | selects the element with id=‘button1.’       |
| .on(‘click’, function() {        | calls unnamed function on click.             |
| $.ajax({ 		           | shortcut for beginning an ajax call          |
| url: ‘/api/1/resource1’,         | same as passing ?url=/api/1/resource1.       |
| data: {        },	           | data formatted as JSON                       |
| success: function (response) { } | whatever you want to happen when it finishes |

**Request Parameters**

    url: 
        Will be a url for twitter’s API
    data: 
        This is how we will pass the text post and authentication information to twitter.  
        The API will do the rest for us :)
    success:	
        We should probably display a message to notify that a post was made.  
	Maybe even just a little twitter icon that goes from transparent to color.  


## What needs to be done

**JQuery Selection**	
-    Find event triggered on sign-in on logbook.php. 

**Assemble post using js**	
-    Get show name, DJ names from logbook.php variables.  
-    Concatenate them to build text post.
-    'Live now on WSBF-FM Clemson, Matt & Ella with DJ Matt and DJ Ella.' 
    
**AJAX call**
-    Specify ajax post to twitter API url, with the text and additional parameters as data.		
-    Figure out what variables Twitter API requires to make a post. 
-    Figure out how authentication will work.
-    Get the username & password for WSBF twitter account
-    Provide success function. For now, we can just toggle a Twitter icon’s visibility.  					

*PROJECT PAUSED SEPT 15*
-    Need to get valid Twitter API-key, which involves contacting Twitter. 