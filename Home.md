package Stack;

public class Stack{

    public int[] stack1=new int[10];
    
    public int top;

public Stack(){


    this.top=-1;
}

public boolean isFull(){


    if(this.top==10-1) {

        return true;
    }

    else {

        return false;
    }
}

public boolean isEmpty(){


    if(this.top==-1)
 
    {

        return true;

    }

    else 

    {

        return false;

    }

}


public void push(int number)

{

    if(isFull()==true)
 
    {

        System.out.println("stack is full");

    }

    else

    {

        this.top=this.top+1;


        stack1[this.top]=number;
    }

}

public void display(){


    if(isEmpty()==true)

    {

        System.out.println("stack is empty");

    }

    else

    {

        System.out.println("\ndisplay the stack elements:");

        for(int c=this.top;c>=0;c--) {


            System.out.print(stack1[c] + " ");


        }

        System.out.println();

    }

}

public int pop(){

    int number = 0;


    if(isEmpty()==true)

    {

        System.out.print("stack is empty, not possible to pop any element");

    }

    else

    {

        System.out.print("pop element=");


        number=this.stack1[this.top];


        this.top=this.top-1;


        System.out.print(number + "     ");


    }

    return  number;

}

public static void main(String[] args)


{

   Stack s=new Stack();


    s.push(100);


    s.push(240);


    s.push(341);


    s.display();


    s.pop();


    s.display();


}


}


## sort array

package sortarray;


public class Sortarray {


public int[] arr1;


public Sortarray(int[] a){


this.arr1=a;


}


public void display(){


System.out.println("\n array ");


for(int i=0;i<this.arr1.length;i++)


{


    System.out.print(this.arr1[i] + "  ");


}

}


public void sortarraymethd()


{


for(int i=0;i<arr1.length;i++)


{


 for(int j=i+1;j<arr1.length;j++)


{

    int temp;


    if(arr1[i]>arr1[j])


    {


        temp=arr1[i];


        arr1[i]=arr1[j];


        arr1[j]=temp;


    }


}

}

}


public static void main(String[] args) {


int[] a={9,0,2,3,1,6,7,8,4,5};


Sortarray srt=new Sortarray(a);


System.out.println("\n array before sorting");


srt.display();


System.out.println("\n array after sorting");


srt.sortarraymethd();


srt.display();


}


}

Status API Training Shop Blog About
