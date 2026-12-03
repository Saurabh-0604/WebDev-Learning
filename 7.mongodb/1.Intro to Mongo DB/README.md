## SQL (Sequel / relational) Database

# User Table
id (PK), name, surname, emailID, issuedBook (FK -> BOOK.id)
1
2
3
4

# Book Table
id (PK), name, author, genre, price, puplisher 
1
2
3


SELECT * FROM User


## NoSQL Database / Non-Relational (MongoDB)
>> Collection >> Documents

Syntax
    Doc1: {
        "key" : "value"
    }
// BSON : Binary Script Object Notation

# User Collection
    Doc1: {
        "_id": ObjectId('acet12345'),
        "name": "Saurabh",
        "surname": "Gupta",
        "emailId": "sgupta2345@gmail.com"
        "book": {
            "_id": ObjectId('xyz9876'),
            "title": "abc",
            "author": "pk",
        }
    }

    Doc2:{

    }

    Doc3:{
        
    }

    Doc4:{
        
    }

# Book Collection
    Doc1: {
        "_id": ObjectId('xyz9876'),
        "title": "abc",
        "author": "pk",

    }

    Doc2: {}
    Doc3: {}