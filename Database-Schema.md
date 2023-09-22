create database rewards_program_db;  
use rewards_program_db;  

create table transactions_tbl  
(  
    transactionId bigint NOT NULL PRIMARY KEY,  
    customerId bigint NOT NULL,  
    transactionDate int NOT NULL,  
    transactionAmount float NOT NULL  
);  `
  
create table rewards_tbl  
(  
    customerId bigint NOT NULL,  
    rewardYearMonth int NOT NULL,  
    rewardPoints int NOT NULL,  
    CONSTRAINT pk_customer_month PRIMARY KEY (customerId, rewardYearMonth)  
);  

create table rules_tbl  
(  
    ruleId int NOT NULL PRIMARY KEY,  
    lowerBound int NOT NULL,  
    upperBound int,  
    rewardRate int NOT NULL  
);  
