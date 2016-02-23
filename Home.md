Connect Wiki Pages:

* [Installation Guide](https://github.com/hpi-swt2/hpi-hiwi-portal/wiki/Installation-Guide-German)
* [Deployment on VM](https://github.com/hpi-swt2/hpi-hiwi-portal/wiki/Deployment-on-VM)

## Remarks
Alumni:
- email: holds private email  
- alumni_email: holds prefix of the alumni email address  
- after importing an alumni, a new alumni instance is created  
- after the alumni accepts the invitation, a new student instance is created whose alumni email is taken over  
- When trying to remind alumni from a given CSV file, the only important thing is the HPI username (john.doe). Make sure that the first rows are not empty and that the column name of the column for the alumni usernames is alumni_email.

Deployed VM:
- to directly access the database via ```rails c```, the easiest way is to trust all connections from localhost in pg_hba.conf