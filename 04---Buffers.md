On the most basic level, all information processed through a computer is read as 1's and 0's.  We perform math on the stream of binary data in order to manipulate it to make performing tasks easier.  Even things like the symbols, numbers, and letters in our editors originate from 1's and 0's.

We have the ability to view and manipulate this stream of information in Node in an object called a Buffer.  The buffer holds the binary output data as it's computed, and delivers it in a easy to use way.  With Buffer in Node, we can capture a specific number of bits (16, 32, etc...) and apply math to transform the binary data to be usable ('hex', 'base10', base64', etc...).  Node also has the ability to create it's own buffers.

