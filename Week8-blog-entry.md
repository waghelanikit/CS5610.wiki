# Week 8 experiments

* Experiments with Mongoose JS
* Experiments to List Update Delete and Create data in mongodb
* mirroring server side objects on client for ease of access and processing

Implemented mongoose JS based artist collection application, It lists all the documents in artists.collection on mongo server. Application has enabled functionality of deleting adding and editing the documents as well as sub documents. For example, You can add a song to an album of an artist and also edit or delete them maintaining data integrity and consistency. 

It is tricky to search all the songs for a particular artist or albums with a particular song. This problem can be addressed with db.[TABLE].aggregate(fn).