Welcome to the Jdollarshell wiki!
=================================

J$shell is a programming language invented by wilmix jemin at years 2014 to 2019 and it is used with writ technologies. ie) J$shell Project took place between Jan 2014 to Feb 2019...
J$shell supports Obfuscuation, prevents code stealing. J$Shell p.l also comes with J$shell CWE-Editor. J$Shell p.l is invented in Gdollar p.l and Java. but J$ShellCWEEditor is invented in C#. J$Shell program also connect with Wnosql(*) Securable Database.

Major advantages  of  JDollarshell-cdollar
============================================

=>has Beautiful attractive keywords
=>used  in software development
=>run and  compile at same  time
=>intermediate  code  .C$ is used.
=>J$shell-cdollar  has advanced concepts..
=>Graphics  quality is best one.
=>It is used  for billing, datastructures creation and used  for forms creation
=>used  with wnosql db.


J$shell-CWE-Editor
===================
J$shell-CWE is  the  editor  invented in C# by  wilmix jemin j.This  is  focused
for  compiling and   running  .j$shell files, prevent code stealing,prototype.This CWE Editor screenshot  is  given below..

![JDollarshell-CWE Editor](https://ea26469f-a-62cb3a1a-s-sites.googlegroups.com/site/wilmixfastmanagementlifecycle/home/JDollar-cshell1.png?attachauth=ANoY7cqHcsL0cPXifUWBh_72E9JvaTC_XJaLXXnrspb5ShBkRjp4CP364Qc0SLmQorVs7PQL3Kp8v-vto95qjVNRQXzDDXs1OMA5_fa0fkNoHKgiVoMyb8uZ4rR_FMiIV2cHfxCcAAuV8m6b2DqeB1IBLDrdo46ATMsWpUpSbtDQcj1Uy1U0V_7PbLJfP49BBM8k8Ahiz_ruF8Bo6BLrv-l4KCzYZ4CsE9yN3vqT4IJAAMHuqiy038ms5z9Lhdth3SbgiYvxGxJZ&attredirects=0)

J$shell-cdollar
==============
J$shell-cdollar is  the  editor  invented in C# by  wilmix jemin j.This  is  focused
for  compiling and   running  .cdollar files.This CWE Editor screenshot  is  given below..

![JDollarshell-Cdollar Editor](https://ea26469f-a-62cb3a1a-s-sites.googlegroups.com/site/wilmixfastmanagementlifecycle/home/JDollar-cshell.png?attachauth=ANoY7cpkJWwAPQL4lqfkJ-OJ1Iy-fahBqQiaJt3Dgvn5tDEpViIFkIs5H5kUssVwS99h9VIs-wjSVuGKX7IiI9lBpi41B3Djjs15NTSgSwehiGnsqHeOxQyh-IPAOFXPf-6J8FlGm2wl9mV7aCtSXysOcnvgykJ3YXOseBUNYPTYGYcCSJ3zVr81iBBcsi0832Xy5Nomx-5q1WemM_cSlf1lut7fyN92V6DUITy7d5sELihZzjlwP08RmkhcYy2sou36eAH7gcqW&attredirects=0)
SYNTAX for J$Shell 
==================

<JSHELL>

<USE> package;
<PACK> packagename
<%
    <CLASS> classname
    {
        public void main()
        {
         
<$ J$shell source code %>
 
  


%>

?>



ABOUT J$Shell
================

J$shell contains J$Shell-Cdollar Advanced DataStructures,C/C++ oops called  as  J$shell oops.

J$Shell also  be  used to create  datastructures..

J$Shell also contains  J$C$Shellpackages.. So no need  to study CDollar p.l.




Example-1 :Write  a  J$Shell program using pointer
========   ======================================= 


<Jshell>
<PACK> MyP
{
    <CLASS> Programs
    {
        public void main()
        {
            

	<Str>  s="dsdds";

// pointer {*} pointer name (l) Pointers ( variablevalue) 
		
		{*} l Pointers (s);  
// add s value to Pointer l		
l.add(s);
		
		for (int i = 0; i NOT= l.size(); i = i + 1)
		{
		
		<OBJECT> obj=l.GETKEY(i);
			<PRINTLN>(obj);
			
			
			
		}
		
		
              
                
               
     %>

?>

Output:
=======

dsdds
dsdds

NOTE: When you compile the  program  using J$SHELL-CWEEDITOR you will get pointer.Jshell object file

and  *.exe and  *.dll file  in  output folder.

==================================================================================================
Example-2 : Write a J$Shell program  using J$Shelloops concepts  BAG for constructing Tree.
===========


<Jshell>

<USE> CUTIL;
<PACK> HierachialTree
<%
    <CLASS> roots
    {
        public void main()
        {
         

 Bag  tree <NEW> Bag();
 
  Bag  Member <NEW> Bag();

       
Member.PUT("A","CLASS5");
Member.PUT("B","CLASS5");
Member.PUT("C","CLASS5");
Member.PUT("D","CLASS5");
Member.PUT("CLASS6","CLASS6");
 Bag  slibings <NEW> Bag();
slibings.PUT("A","s1");
slibings.PUT("A","s2");
slibings.PUT("B","s11");
slibings.PUT("B","s21");
slibings.PUT("C","s12");
slibings.PUT("C","s22");
Bag  activity <NEW> Bag();
activity.PUT("s1","cricket");
activity.PUT("s2","read");
activity.PUT("s21","swim");
activity.PUT("s12","swim");
tree.PUT(1,Member);
tree.PUT(2,slibings);
tree.PUT(3,activity);


activity.remove("s1","cricket");
tree.remove(3,activity);
tree.PUT(3,activity);



<PRINTLN>("output="+tree.containsValue(Member));
              
  <PRINTLN>("outputTree="+tree);
   


%>

?>

Output
======

output=True
outputTree={1=[{A=[CLASS5], B=[CLASS5], C=[CLASS5], D=[CLASS5], CLASS6=[CLASS6]}], 2=[{A=[s1, s2], B=[s11, s21], C=[s12, s22]}], 3=[{s2=[read], s21=[swim], s12=[swim]}]}












