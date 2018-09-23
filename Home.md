NAME                                                                                                     
       bzmore, bzless - file perusal filter for crt viewing of bzip2 compressed text                     
                                                                                                         
SYNOPSIS                                                                                                 
       bzmore [ name ...  ]
       bzless [ name ...  ]
                                                                                                         
NOTE                                                                                                     
       In the following description, bzless and less can be used interchangeably with bzmore and more.
                                                                                                         
DESCRIPTION                                                                                              
       Bzmore  is a filter which allows examination of compressed or plain text files one screenful at
       a time on a soft-copy terminal.  bzmore works on files compressed with bzip2 and also on uncom‐
       pressed  files.   If  a  file does not exist, bzmore looks for a file of the same name with the
       addition of a .bz2 suffix.                                                                        
                                                                                                         
       Bzmore normally pauses after each screenful, printing --More-- at the bottom of the screen.  If
       the  user  then types a carriage return, one more line is displayed.  If the user hits a space,   
       another screenful is displayed.  Other possibilities are enumerated later.                        
                                                                                                         
       Bzmore looks in the file /etc/termcap to determine terminal characteristics, and  to  determine
       the default window size.  On a terminal capable of displaying 24 lines, the default window size   
       is 22 lines.  Other sequences which may be typed when bzmore pauses, and their effects, are  as
       follows (i is an optional integer argument, defaulting to 1) :
                                                                                                         
       i<space>
              display i more lines, (or another screenful if no argument is given)
                                                                                                         
       ^D     display 11 more lines (a ``scroll'').  If i is given, then the scroll size is set to i.
![](https://user-images.githubusercontent.com/43514966/45930183-53f0b780-bf7a-11e8-970c-5addc9a6031c.jpg)
![](https://user-images.githubusercontent.com/43514966/45930212-b47ff480-bf7a-11e8-8f63-a20d568dbd1f.png)
