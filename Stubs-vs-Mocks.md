# Stub with an example 

A stub is nothing but a class which contains dummy data. To understand this concept more clearly, let me illustrate with an example. 

In this example, we will create a student interface called IStudent, and a student business logic called StudentBusinessImpl. 

### ****IStudent.java****

`public interface IStudent {`
	
	`public List<String> getStudentCourses(String lastName);`
		
`}`
 

This interface contains a method which retrieves a student's courses based on last name. 

### **StudentBusinessImpl.java**

`public class StudentBusinessImpl {`
	
	`IStudent student;`

	`public StudentBusinessImpl(IStudent student) {`
		`super();`
		`this.student = student;`
	`} `
	
	`public List<String> filterJavaCourses(String lastName)`
	`{ `
		`//get the list of courses for a particular student `
		`List<String> courses = student.getStudentCourses(lastName);`
		
		`// Create a list to store courses with Java `
		`List<String> javaCourses = new ArrayList<String>(); `
		`// count courses containing the word Java `
		`for(String course: courses){ `
			
			`if(course.contains("Java"))`
				`javaCourses.add(course); `
		`}`
		
		`return javaCourses;`
	`}`

`}`

The business class contains a method called **filterJavaCourses**, which retrieves a student's java courses. It first calls the interface method to get all the courses for a specific student, filters out the java courses and stores the java courses in the new array called **javaCourses**. 

The goal is to unit test the filterJavaCourses method using a stub. 

### 1. Create a stub class which implements Student interface and return a dummy list of courses regardless of the student name. _

**StudentStub.java**

`public class StudentStub implements IStudent {`

	`public List<String> getStudentCourses(String lastName) {`
		 
		`return Arrays.asList("Java For Beginners", "Advanced Data Structures");`
	`}`
`}`

This class stubs the getStudentCourses and returns a hard coded list of courses. 


### 2. Create a stub student business impl class which uses the stub method created above instead of the actual method. 

**StudentBusinessImplStub**

`public class StudentBusinessImplStub {`

	`@Test`
	`public void testFilterCourses_usingAStub() {`
		`//this will return the hard coded data `
		 `IStudent student = new StudentStub(); `
		 
		 `//Create an instance of StudentBusinessImpl`
		 `StudentBusinessImpl studentBusinessImpl = new StudentBusinessImpl(student); `
		 
		 `//Call the course method and pass any name since the result is not dependent on name`
                `  //This method will now access the StudentStub object and retrieve the hard coded data` 
		 `List<String> getJavaCourses = studentBusinessImpl.filterCourses("dummy"); `
		 
		`//check if the size is same `
		 `assertEquals(1, getJavaCourses.size()); `
		 `//check if the content is same `
		 `assertEquals("Java For Beginners", getJavaCourses.get(0));`
		 
		 
	`}`

`}`

THAT'S IT!!! We have successfully created a stub class and tested our results. 

### **Disadvantage of Stub**

A major disadvantage of stub is testing for dynamic conditions. In other words, what if we wanted to test for a scenario for an empty list or a list with three values or a list with two values? We will basically have to tweak the **StudentImpl ** code to handle all these scenarios. Hence, the code becomes complex and messy. 

Also, what if we add another method in the interface ? The **StudentImpl** class will have to implement the method and again will have alot of things to maintain. 

To avoid this, we use _Mock_.


### **Mocking with Mockito **

Mocks are objects that simulate the behavior of real objects and they are dynamically created at run time. No need to create classes to hard code data. 

### **1. Add the following static imports** 

Window > Preferences > Java > Editor > Content Assist > Favorites
org.junit.Assert
org.mockito.BDDMockito
org.mockito.Mockito
org.hamcrest.Matchers
org.hamcrest.CoreMatchers


2. Create a mock class for the Student business logic. 

### **StudentBusinessImplMockTest**

`public class StudentBusinessImplMock {`

	`@Test`
	`public void testFilterCourses_usingAMock() {`
		
		`//create a mock implementation object of the student interface `
		`//Unlike in stub example, we did not create any student stub class `
		`// and did not hard code any data `
		 `IStudent student = mock(IStudent.class) ;`
		 
		 
		 `//Tell mockito what to return when we pass name = "Dummy"`
		`// We have to tell our mock what to return otherwise it will return null `
		 `List<String> courses = Arrays.asList("Java For Beginners", "Advanced Data Structures");`
		 `when(student.getStudentCourses("Dummy")).thenReturn(courses);`
		 
		 
		 `//Create an instance of StudentBusinessImpl and pass the mock object `
		 `StudentBusinessImpl studentBusinessImpl = new StudentBusinessImpl(student); `
		 
		 `//Call the course method and pass any name since the result is not dependent on name`
		 `// This method internally calls the getCourses method of the mock object`
		 `List<String> getJavaCourses = studentBusinessImpl.filterCourses("Dummy"); `
		 
		`//check if the size is same `
		 `assertEquals(1, getJavaCourses.size()); `
		 `//check if the content is same `
		 `assertEquals("Java For Beginners", getJavaCourses.get(0));`
		 
		 
	`}`

`}`

As you can see from the code, no Stub Class with dummy values was created. The data was created in the method using mockito. So now, if I want to test for an ampty list scenario, the only class that I am dealing with is this class. Therefore, I will just create another method and tell mockito to return an empty list. 
