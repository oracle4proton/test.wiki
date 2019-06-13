db.pdata.aggregate([{$group:{email:$email,count:{$num:1}}},{$match:{count:{$gt:1}}}]).sort({num,-1})

myquery = { "email": "email" }
mydoc = mycol.find(myquery)
for index in range(len(mydoc)-1):
	mycol.delete_one(myquery)
