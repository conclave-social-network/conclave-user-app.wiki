Essentially, users host their own nodes, and those nodes connect and communicate with each other directly across the DBMP network.

When you create a node, you register your node with one or more distribution center servers and one or more message relay servers. To send a message, you encrypt it with the distribution center's public key and hand it to a message relay. The message relay would deliver the message to the distribution center (which doesn't know who the original sender is). The message relay also doesn't know the content of your message or who it is intended for, because it is encrypted with the distribution center's private key. 

The distribution center decrypts the message using it's own private key (which is how it "opens" the envelope) and delivers it directly to the recipient in real time. The distribution center can't see the contents of your message, because that part is encrypted using the recipient's public key - all it can see is the recipient id.

This is much faster than direct communication across great distances. And users can run their nodes on client devices like phones and home computers, instead of having to host servers.
