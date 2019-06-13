Welcome to the test wiki!
db.pdata.aggregate([{$group:{email:$email,count:{$num:1}}},{$match:{count:{$gt:1}}}]).sort({num,-1})
