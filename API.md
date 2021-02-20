
# User Credentials login
http://{{env-name}}/busservices/auth/getAuthToken?namespaceCode=bits&username=xxxxxx&password=xxxxxxxxx&devicemedium=WEB&authenticationTypeCode=BITSUP

# Guest AuthToken - POST
http:/{{env-name}}/busservices/{{auth-token}}/auth/getGuestAuthToken?namespaceCode=vkvtravels&devicemedium=MOB

# Logout
http://{{env-name}}/busservices/{{auth-token}}/user/logout

# Session Verify
http:/{{env-name}}/busservices/{{authtoken}}/verify

# Station
http:/{{env-name}}/busservices/{{auth-token}}/commerce/station

# Route
http:/{{env-name}}/busservices/{{auth-token}}/commerce/route

# User Profile
http:/{{env-name}}/busservices/{{auth-token}}/user/profile

# Generate OTP for customer Login/Register
http:/{{env-name}}/busservices/auth/{{auth-token}}/customer/9042395645/otp/generate

# Validate Customer mobile number and OTP

# Update Registered User Profile

# Search Result
http:/{{env-name}}/busservices/{{auth-token}}/commerce/search/STF17D51/STF17D52/2021-02-20

# Passenger Details Pre-Fill
http://{{env-name}}/busservices/{{auth-token}}/commerce/passengerdetails?mobileNumber=9940379373&seatCount=1

# Active Payment Gateway
http://{{env-name}}/busservices/{{auth-token}}/commerce/payment/gateway/options

# Tentative Block seat - POST
http://{{env-name}}/busservices/{{auth-token}}/commerce/ticket/blockingV3

`{"emailId":"javakarsoft@gmail.com","phoneBookingFlag":false,"mobileNumber":"9940379373","orderDetails":[{"boardingPoint":{"code":"STP5885658N"},"ticketDetails":[{"seatCode":"BLKBQJD25","passengerGendar":"M","passengerName":"Testin","passengerAge":"23","seatFare":"750","seatName":"<span>29</span>"}],"journeyType":"OW","travelDate":"2021-02-25","tripCode":"88N1999S210225D","droppingPoint":{"code":"STP1B85223C"},"fromStation":{"code":"STF17D51"},"toStation":{"code":"STF3OEX206"}}],"paymentGatewayProcessFlag":true,"gatewayPartner":{"code":"PGTL12D551"},"responseUrl":"http://localhost/portal/mrmtravels/search/payment-response","additionalAttributes":{"GST_IN":"33APJPJ9053Q1Z9","GST_TRADE_NAME":"BRO Tech","GST_EMAIL":"javakarsoft@gmail.com"}}`

Response : `{"status":1,"datetime":"2021-02-21 04:38:10","data":{"code":"AXPL2L438A276","phoneBookingFlag":false,"paymentRequestUrl":"https:/secure.payu.in/_payment","transactionCode":"AXPL2L438A276","gatewayInputDetails":{"amount":"788","firstname":"Guest","udf5":"r2bits","udf3":"WEB","surl":"https:/www.asianxpress.in/busservices/commerce/payment/response?eTransactionCode=AXPL2L438A276","udf4":"Onward Trip","udf1":"Chennai - Bangalore 2021-02-25 12:30:00","udf2":"asianxpress","phone":"9940379373","furl":"https:/www.asianxpress.in/busservices/commerce/payment/response?eTransactionCode=AXPL2L438A276","action":"https:/secure.payu.in/_payment","productinfo":"Ticket","key":"IsMRM4","email":"javakarsoft@gmail.com","hash":"de32790ed9960233085b4a0487b07bb63f8f3b2695c65a7e4dd438aca9f31f84b4360e25857f00a3c34b16ddad99e2144e75492c33fd370f67986fe37c388ef4","txnid":"AXPL2L438A276"},"currentBalance":0,"paymentGatewayProcessFlag":true}}`

# Organization/Branch Details
http://{{env-name}}/busservices/{{auth-token}}/commerce/organization

# Confirm Ticket
 http://{{env-name}}/busservices/{{auth-token}}/commerce/ticket/confirm/AXPL2L438A276

# Ticket Details
http://{{env-name}}/busservices/{{auth-token}}/commerce/ticket/AXPL2L438A276

# Notification 
http://{{env-name}}/busservices/{{auth-token}}/commerce/ticket/AXPL2L438A276/notify?mobilenumber=

# Tracking - Trip Info
http://{{env-name}}/busservices/{{auth-token}}/trip/info/{{tripCode}}

# User Session Restore - POST
http://{{env-name}}/busservices/auth/{{auth-token}}/customer/9940379373/validate/sessiontoken/WEBL2L451N280

# User Booked Ticket History
http://{{env-name}}/busservices/{{auth-token}}/report/dynamic/map/RQF73LD14

# Update Ticket Mobile number
  http://{{env-name}}/busservices/{{auth-token}}/commerce/edit/AXPL2L438A276/mobile/update
`{"ticketCode":"AXPL2L438A276","oldMobileNumber":"9940379373","newMobileNumber":"9940379373","emailId":"javakarsoft@gmail.com"}`

# Update/Edit boarding Point
/{authtoken}/commerce/edit/{ticketCode}/boardingPoint/update
`{"ticketCode":"AXPL2L438A276","oldBoardingPointCode":"STP1B85223C","newBoardingPointCode":"STP1B85223CB","emailId":"javakarsoft@gmail.com"}`

# Ticket Reschedule
##Transfer Terms
http://{{env-name}}/busservices/{{auth-token}}/commerce/ticket/{ticketCode}/transfer/terms

## Confirm Schedule

# Ticket Cancel
## isCancel
## Confirm Cancel

# Trip Cancellation Terms
http://{{env-name}}/busservices/{{auth-token}}/commerce/terms/{tripCode}/{fromStationCode}/{toStationCode}/{travelDate}

# Terms
http://{{env-name}}/busservices/{{auth-token}}/commerce/terms

# Schedule Gallery Image
http://{{env-name}}/busservices/{{auth-token}}/commerce/gallery/{tripCode}/image

# Validate Coupon
http://{{env-name}}/busservices/{{auth-token}}/commerce/addonsV3/discount/{couponCode}


# Wallet


