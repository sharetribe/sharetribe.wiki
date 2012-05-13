# Migration from using ASI to run Kassi without ASI

NOTE: You only need this guide if you have existing installation of Kassi using ASI and want to copy the data from ASI to your Kassi database and start using it in stand alone mode (which is now the default mode).

1. Shutdown the server process if running
1. Backup your databases if you want to be sure that nothing is lost
** e.g. `mysqldump -u root -p kassi_production > kassi_backup.sql`
1. You should have the code updated to latest version in master branch
1. You should have run the migrations to update the Kassi DB `rake db:migrate`
1. Edit your config.yml (see newest [config.example.yml](https://github.com/sizzlelab/kassi/blob/master/config/config.example.yml) if your config.yml is missing the new variables)
** to make the passwords copied from ASI to work, you'll have to set `use_asi_encryptor` to true
** to make the migration script run, the `use_asi` must be set true at this point
1. In app/models/person.rb there is different functionalities for cases when ASI is used and when not. The migration script needs both, so you need to do a small manual change to that file.
** copy the following chunk of text and paste it in the person model, (e.g. around line 90 between `serialize :preferences` and `if not ApplicationHelper::use_asi?` and save the file.
 

 * Image paperclip asetukset pitää siirtää pois if-lausessata person.rb:ssä!
	 * käsin serverillä
 * curl komennon asennus
 * Rake scripti: rake RAILS_ENV=production kassi:fetch_people_data_from_asi
 * Console script ASIssa   
 * cp userdata.yml  kassin kansioon
 * console script Kassissa
 * configissa use_asi -> false
 * person.rb:ssä image jutut takas
 * Serveri takas ylös, väliaikais ilmoitus pois
 * Testaa että kaikki toimii.