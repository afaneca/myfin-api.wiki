# Database
## Migrations - changes to DB Schema
MyFin currently depends on [Prisma](https://www.prisma.io/) for DB handling and migrations.

After making a change to a schema of the DB, run the following command to automatically generate the migration file:
````sh
prisma migrate dev
````