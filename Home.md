# Local Database Service 

## Heroku link to the service: https://powerful-depths-7255.herokuapp.com/ws/people

Communication: SOAP, XML

### Available services:

 **readGoalList**

_Description: Reads the list of available goals_ 

 _Produces: text/xml_

_Parameters: no_

_Example:_

`<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:readGoalList>
  </m:readGoalList>
</soap:Body>
</soap:Envelope>`

 **readGoal**

_Description: Reads one goal, specified in the parameter_

   _Produces: text/xml_

   _Parameters: goalId_

_Example:_

`<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:readGoal>
    <goalId>1</goalId>
  </m:readGoal>
</soap:Body>
</soap:Envelope>`

 **readAchivedGoalList**

_Description: Reads the list of achivements regarding to a person, specified in the parameter_

   _Produces: text/xml_

   _Parameters: personId_

_Example:_

`<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:readAchivedGoalList>
	<personId>1</personId>
  </m:readAchivedGoalList>
</soap:Body>
</soap:Envelope>`

 **readAchivedGoal**

_Description: Reads one achived goal,regarding to a person, specified in the parameter_

   _Produces: text/xml_

   _Parameters: idAchivement_
_Example:_

`<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:readAchivedGoal>
    <idAchivement>1</idAchivement>
  </m:readAchivedGoal>
</soap:Body>
</soap:Envelope>`

 **saveAchivedGoal**

_Description: Saves an achived goal regarding to a person_

   _Produces: text/xml_

   _Parameters: personId_

_Example:_

`<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:saveAchivedGoal>
    <personId>1</personId>
    <achivedGoal>
           <achivedGoal>
               <idGoal>1</idGoal>
               <goalValue>8 hours of sleep a day</goalValue>
           </achivedGoal>
         <achivementDate>2016-01-16</achivementDate>
    </achivedGoal>
  </m:saveAchivedGoal>
</soap:Body>
</soap:Envelope>`

 **readPersonList**

_Description: Reads the list of persons_

   _Produces: text/xml_

   _Parameters: no_

_Example:_

`<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:readPersonList>
  </m:readPersonList>
</soap:Body>
</soap:Envelope>
`

 **readPerson**

_Description: Reads one person_

   _Produces: text/xml_

   _Parameters: personId_

_Example:_

`<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:readPerson>
    <personId>1</personId>
  </m:readPerson>
</soap:Body>
</soap:Envelope>`

 **updatePerson**

_Description: Updates one person person_

   _Produces: text/xml_

   _Parameters: personId, information to update_

_Example:_

`<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:updatePerson>
        <person>
            <idPerson>2</idPerson>
            <firstname>NewNAmeToHim</firstname>
            <lastname>Pinco</lastname>
            <birthdate>1982-06-08 18:00:00</birthdate>
            <email>pinco.pallino@gmail.com</email>
            <username>pinco</username>
            <healthProfile/>
        </person>
  </m:updatePerson>
</soap:Body>
</soap:Envelope>
`

 **createPerson**

_Description: Creates a person_

   _Produces: text/xml_

   _Parameters: person object to create_

_Example:_

`<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:createPerson>
      <person>
                <firstname>newPersonAgain</firstname>
                <lastname>WithCreate</lastname>
                <birthdate>1945-01-01 00:00:00</birthdate>
                <email>chuck.norris@gmail.com</email>
                <username>chuck.norris</username>
                <healthProfile>
                    <lifeStatus>
                        <measureType>
                            <idMeasureDef>1</idMeasureDef>
                            <name>weight</name>
                        </measureType>
                        <value>72.3</value>
                    </lifeStatus>
                    <lifeStatus>
                        <measureType>
                            <idMeasureDef>1</idMeasureDef>
                            <name>weight</name>
                        </measureType>
                        <value>86</value>
                    </lifeStatus>
                </healthProfile>
            </person>
  </m:createPerson>
</soap:Body>
</soap:Envelope>
`

 **deletePerson**

_Description: Deletes a person_

   _Produces: text/xml_

   _Parameters: personId_

_Example:_

`<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:deletePerson>
    <personId>2</personId>
  </m:deletePerson>
</soap:Body>
</soap:Envelope>
`


 **readPersonHistory**

_Description: Reads the history of a person specified in the parameter, regarding to a measure type_

   _Produces: text/xml_

   _Parameters: personId, measureType_

_Example:_

`<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:readPersonHisotry>
      <personId>1</personId>
      <measureType>weight</measureType>
  </m:readPersonHisotry>
</soap:Body>
</soap:Envelope>
`

 **readMeasureTypes**

_Description: Lists all the measure types_

   _Produces: text/xml_

   _Parameters: no_

_Example:_

`<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:readMeasureTypes>
  </m:readMeasureTypes>
</soap:Body>
</soap:Envelope>
`


 **readPersonMeasure**

_Description: Reads one measure of a person_

   _Produces: text/xml_

   _Parameters: personId, measureType, mid_

_Example:_

`<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:readPersonMeasure>
      <personId>1</personId>
      <measureType>weight</measureType>
      <mid>1</mid>
  </m:readPersonMeasure>
</soap:Body>
</soap:Envelope>
`

 **savePersonMeasure**

_Description: Saves a new measure for a person_

   _Produces: text/xml_

   _Parameters: personId, value to save_

_Example:_

`<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:savePersonMeasure>
	<personId>1</personId>
    <lifeStatus>
        <measureType>
  	     <idMeasureDef>2</idMeasureDef>
             <name>height</name>
        </measureType>
       	<value>186</value>
     </lifeStatus>
  </m:savePersonMeasure>
</soap:Body>
</soap:Envelope>
`

**updatePersonMeasure**

_Description: Updates a measure to a person_

   _Produces: text/xml_

   _Parameters: personId, mid, value_

_Example:_

`<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:updatePersonMeasure>
	<personId>1</personId>
    <history>
        <mid>5</mid>
        <value>201</value>
        <created>2015-12-01 16:22:58</created>
    </history>
  </m:updatePersonMeasure>
</soap:Body>
</soap:Envelope>
`
