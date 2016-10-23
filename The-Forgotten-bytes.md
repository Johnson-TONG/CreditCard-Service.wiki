The decimal number of 25 in byte format : 1 1 0 0 1 0 0 0, each byte has 8 bits.

 > > byte[] bytes = { 0, 0, 0, 25 };  <br />
> >  if (BitConverter.IsLittleEndian)<br />
> >  &nbsp;&nbsp;Array.Reverse(bytes);<br />
> >  int i = BitConverter.ToInt32(bytes, 0);<br />
> >  Console.WriteLine("int: {0}", i);<br />
> >  // Output: int: 25<br />  
<br />

The decimal number of 201805978 in byte format is <b>00001100 00000111 01010000 10011010</b>, which has 4 group of 8 bits</br>

with the Hex format is : <b>0C 07 50 9A</br>

> > byte[] bytes = BitConverter.GetBytes(201805978); </br />
> > Console.WriteLine("byte array: " + BitConverter.ToString(bytes)); <br />
> > // Output: byte array: 9A-50-07-0C



