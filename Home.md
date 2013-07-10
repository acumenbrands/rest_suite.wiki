Welcome to the rest_suite wiki!

Simple Example code in NodeJS to instantiate a new NetSuite Object
==================================================================
`
var prettyjson = require('prettyjson');
var request = require('request');

var headers = {
  'Content-Type': 'application/json',
  'authorization': "NLAuth nlauth_account=TSTDRV1015773,nlauth_email=youremail@test.com,nlauth_signature=secret,nlauth_role=3"
};

var options = {
  uri:'https://rest.na1.netsuite.com/app/site/hosting/restlet.nl?script=293&deploy=1',
  method: 'POST',
  headers: headers,
  json:{
      'record_type': 'salesorder'
    }
};

request(options, function(error, res, body) {
    console.log(prettyjson.render(body));
}).end();

`