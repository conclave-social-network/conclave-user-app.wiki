The individual users of Conclave communicate with each other across a DBMP (Double-blind Message Protocol) network.

1) bob gives alice his user id
2) alice uses her app to connect to a distribution center and look up bob by his userid. the distribution center gives bob's public key to alice's app.
3) whether alice sends bob a connection request is unknown to the distribution center.
4) alice's app uses DBMP to send bob's app a connection request. the message is encrypted using his public
key. it also contains alice's public key.
5) bob can deny the connection request, or he can accept it by sending back an "accept" message, encrypted with her public key.
6) now alice and bob can send direct messages across the network to each other using each other's public keys.
7) alice can also use the platform to ask to see posts that bob has decided to give her access to. bob uses the platform to send her all the posts, or at her option, posts that she hasn't seen yet.
8) along with the posts, bob sends her all the comments on his posts. if alice has blocked any of the commenters, her app will not show her their comments.
9) keep in mind that alice may be able to keep a plaintext record of any post that bob gives her access to, and all the comments on that post, forever. there is no way to prevent this. if bob decides to delete, or a post or a comment after alice has seen it, she might still be able to see the original version if she has taken a screenshot of it, or if she makes her own client app (which at least a few people will do).
10) the same goes for any direct messages bob sends to alice.
11) at any point, bob or alice may break the connection. if alice disconnects from bob, then bob's subsequent requests to see alice's direct messages and posts will simply be refused by her app. alice may also choose to filter out all content from bob so that she no longer sees it.
12) however, if alice and bob are both connected to sarah, and alice comments on one if sarah's posts, bob will still see it. this is a severe weakness of the system, because it is technically a "shadow ban." **
13) if bob breaks his connection with alice, then others will still see her comments on his posts, and so will he. but she will no longer see his posts or be able to comment on them.
14) there should be a mechanism for bob to delete alice's comments in bulk - either from a single post, or from all his posts.
15) bob can send a direct message to multiple people at the same time. when he does, he can choose to start a separate
DM thread with each recipient or start a "group chat"
16) "group chat" is identical to comments on a post.
17) bob can remove members of a group chat. when he does, they will no longer be able to see other members' messages or post messages of their own. however they will still have a record of the chat history from before they were kicked out of the group.
18) bob can remove members of a group chat without severing his connection with them or blocking them.
19) bob can also prevent individuals from commenting on specific posts without preventing them from seeing others' comments.
20) he can also hide certain posts from certain people, preemptively or retroactively.
21) and can sort people into groups. then he can decide which groups he wants to share certain posts with preemptively, and change which groups he wants to share them with retroactively.