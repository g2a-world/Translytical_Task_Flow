#	Example User data functions for Translytical task flows demos

Check out the below example User data functions for the following Translytical task flow demo scenarios: 

- Modify data record(s)
- Data annotation
- Dynamic notifications
- Approval workflows
    - [Request Discount](#RequestDiscount): Request for an admin to approve a discount
    - [Approve Discount](#ApproveDiscount): Admin can apply the discount
- Augment data on the fly
- Custom AI integration

## Modify data record(s)
## Data annotation

## Dynamic notifications

## Approval workflows
### <a id="RequestDiscount">Request Discount</a>

```python
import fabric.functions as fn
import requests

# Initialize the UserDataFunctions
udf = fn.UserDataFunctions()

#This function is designed for sending an approval request message to a specific Microsoft Teams channel using the Microsoft Graph API
@udf.function()
def RequestDiscount(user: str, comment: str, discount: float, revenue: float, URLfilter: str) -> str :
    try:
        
        # Define the endpoint URL for Microsoft Graph API to send a message to Teams
        team_id = "<team id>"  # Replace with your actual team ID
        channel_id = "<channel id>"  # Replace with your actual channel ID
        url = f"https://graph.microsoft.com/v1.0/teams/{team_id}/channels/{channel_id}/messages"
         

        # Define the headers including the authorization token
        headers = {
            "Authorization": "<auth token here>",  
            "Content-Type": "application/json"
        }
          

        Discountpercent = str(discount) + "%"
        Discountdollars = '${:,.2f}'.format(((discount/100) * revenue))
       
        ApprovalURL = "<Report URL here>" + URLfilter + "%20and%20DiscountValues%2FValues%20eq%20" + str(discount) #add your report URL here
        
        # Define the message body with HTML links
        #I only configured an approval flow for demo purposes. You will need to add reject action as well or remove this option.
        message_body = f"""
            <div>
                <strong>Discount Request from {user}</strong><br>
                <p>Discount percentage: {Discountpercent}</p> 
                <p>Discount total: {Discountdollars}</p>
                <p>Comment: {comment}</p>
                <p>
                    <a href={ApprovalURL} target="_blank">Approve</a>  |   
                    <a href="https://example.com/reject" target="_blank">Reject</a> 
                </p>
            </div>
        """

        # Define the payload
        payload = {
            "body": {
                "content": message_body,
                "contentType": "html"
            }
        }
        
        # Make the POST request to the Microsoft Graph API
        response = requests.post(url, headers=headers, json=payload)
      
        # Check if the request was successful
        if response.status_code == 201:
            return "Approval request successfully posted in Teams."
        else:
            raise fn.UserThrownError("Failed to post approval request.", {"Status code": response.status_code}, {"Response": response.text})  
            
    except Exception as e:
        raise fn.UserThrownError("We ran into an issue.", {"Error:": str(e)})
``` 

### <a id="ApproveDiscount">Approve Discount</a>

```python
import fabric.functions as fn

udf = fn.UserDataFunctions()

@udf.connection(argName="sqlDB", alias="Translytical")
@udf.function()
def ApproveDiscount(sqlDB: fn.FabricSqlConnection, opportunities: str, discountinput: float, comment: str)->str :
    # Opportunity needs to be updated in the table 
    connection = sqlDB.connect()
    cursor = connection.cursor()

    discount = discountinput / 100

    if (discount < 0):
        raise fn.UserThrownError("Discount cannot be negative")
    if (discount > 1):
        discount = discount / 100
    if (discount > 0.50):
        raise fn.UserThrownError("Discount cannot exceed 50%")

    # SQL update command
    SQL_update_command = "UPDATE [dbo].[Opportunity] SET [Discount] = " + str(discount) + " WHERE Opportunity_Number IN (" + opportunities + ")"
    cursor.execute(SQL_update_command)
                           
    # Commit the transaction
    connection.commit()

    # Close the connection
    cursor.close()
    connection.close()
    
    try:
        # Define the endpoint URL for Microsoft Graph API to send a message to Teams
        team_id = "<team id>"  # Replace with your actual team ID
        channel_id = "<channel id>"  # Replace with your actual channel ID
        url = f"https://graph.microsoft.com/v1.0/teams/{team_id}/channels/{channel_id}/messages"
         

        # Define the headers including the authorization token
        headers = {
            "Authorization": "<auth token here>",  
            "Content-Type": "application/json"
        }
                  
  
        # Define the message body with comment
        message_body = f"""
            <div>
                <strong>Approved Discount Request</strong><br>
                <p>Comment: {comment}</p>
            </div>
        """

        # Define the payload
        payload = {
            "body": {
                "content": message_body,
                "contentType": "html"
            }
        }
        
        # Make the POST request to the Microsoft Graph API
        response = requests.post(url, headers=headers, json=payload)
      
        # Check if the request was successful
        if response.status_code == 201:
            return "Discount has been approved and applied. Team has been notified."
        else:
            raise fn.UserThrownError("Failed to post approval request.", {"Status code": response.status_code}, {"Response": response.text})  
            
    except Exception as e:
        raise fn.UserThrownError("We ran into an issue.", {"Error:": str(e)})

```

## Augment data on the fly

## Custom AI integration