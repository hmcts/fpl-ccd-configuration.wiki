Applicant e2e fails for demo if reference data doesn't populate the address. if you want to fix this locally to pass the e2e you can change the following files: 

in enterApplicantEventPage.js, change the below method to populate the address (instead of ref data)

  ```enterApplicantDetails(applicant) {
    const elementIndex = 0;

    I.fillField(this.fields(elementIndex).applicant.name, applicant.name);
    I.fillField(this.fields(elementIndex).applicant.pbaNumber, applicant.pbaNumber);
    I.fillField(this.fields(elementIndex).applicant.clientCode, applicant.clientCode);
    I.fillField(this.fields(elementIndex).applicant.customerReference, applicant.customerReference);
    I.fillField(this.fields(elementIndex).applicant.telephone, applicant.telephoneNumber);
    I.fillField(this.fields(elementIndex).applicant.nameOfPersonToContact, applicant.nameOfPersonToContact);
    I.fillField(this.fields(elementIndex).applicant.mobileNumber, applicant.mobileNumber);
    I.fillField(this.fields(elementIndex).applicant.jobTitle, applicant.jobTitle);
    I.fillField(this.fields(elementIndex).applicant.email, applicant.email);
  }```