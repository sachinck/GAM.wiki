bash command file that pulls a fresh look at google userbase and creates users in service desk:

"
# pull users from Google Workspace GAM command
gam print users fields primaryEmail,givenName,familyName > google_users.csv


