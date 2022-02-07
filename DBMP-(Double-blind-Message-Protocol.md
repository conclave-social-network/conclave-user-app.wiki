Essentially, users host their own nodes, and those nodes connect and communicate with each other directly.

I have been trying to think of a distributed, secure way for nodes to communicate without anyone knowing that they are communicating or what they are saying.

When you create a node, you register your node with one or more distribution center servers and one or more message relay servers. To send a message, you encrypt it with the distribution center's public key and hand it to a message relay. The message relay would deliver the message to the distribution center (which doesn't know who the original sender is). Then it decrypts the message using it's own private key (which is how it "opens" the envelope) and delivers it directly to the recipient in real time. The distribution center can't see the contents of your message, because that part is encrypted using the recipient's public key - all it can see is the recipient id.

This is much faster than direct communication across great distances. And users can run their nodes on client devices like phones and home computers, instead of having to host servers.
