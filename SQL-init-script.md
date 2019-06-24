H2 is an in-memory SQL DB.
Application is configured with: spring.jpa.hibernate.ddl-auto=update.
Therefore, you don't need to run any script to create the DB structure. 
Anyway, the assignment requires the delivery of the script. You can find it below. 

***

`CREATE MEMORY TABLE "PUBLIC"."FEED_ENTRIES"(`
    `"ID" BIGINT NOT NULL,`
    `"DESCRIPTION" CLOB,`
    `"IMAGE_URL" VARCHAR(255),`
    `"LINK" VARCHAR(255),`
    `"PERMALINK" VARCHAR(255) NOT NULL,`
    `"PUB_DATE" TIMESTAMP,`
    `"TITLE" VARCHAR(255) NOT NULL`
`);`

`ALTER TABLE "PUBLIC"."FEED_ENTRIES" ADD CONSTRAINT "PUBLIC"."CONSTRAINT_C" PRIMARY KEY("ID");`
`ALTER TABLE "PUBLIC"."FEED_ENTRIES" ADD CONSTRAINT "PUBLIC"."UK_IKS3215O93Q8XAAWJ9Q6QP5WG" UNIQUE("PERMALINK");`