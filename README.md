# Human.java
class Human{
 private String Name;
private int Age;
private char Gender;
public Human (String Name, int Age, char Gender){
    this.Name=Name;
    this.Age=Age;
    this.Gender=Gender;
}
    public String getName (){
        return Name;
    }
    public int getAge(){
return Age;
    }
    public char getGender(){
        return Gender;
    }
    public void setName(String name){
        this.Name=Name;
    }
    public void setAge(int age){
        this.Age=Age;
    }
    public void setGender(char gender){
        this.Gender=Gender;
    }
}
