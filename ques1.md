1. Fix the Formula

Kely has been tricked by her brother to answer a question with a number. She is preplexed. Her is the question "Fo=23the3*like2+" It took time for her to understand. Now she wants to automate it with a program so that any time her brother comes with such tricky String she could answer with lesser efforts.

Here is what we have to do, seperate the math operators (+,*,+) and digits.
Like in the above string you can see the operators(+,*,+) and digits (2,3,3,2).
Rest all the characters are ignored.

Now arrange the digits and operators in the order of the appearance to get the correct result.
2+3*3+2 to be solved as
(2+3)=5
Then,(5*3)=15
Then, (15+2)=17
So for the given string Fo+23the3*like2+ final answer is 17

Help Kely by writing a program to solve the above given problem.
Prototype: public int fixTheFormula(String input1)

Assumptions
    1. Numbers present in the String are always considered as single digits (0-9)
    2. Only operators used in the String are (+,-,*,/)
    3. Always we will have length+1 numbers to operators(in the above example 3 operators and 4 numbers).

Sample Input/Output-1:
input1=we8+you2-7to/*32
output=2
Explanation: Here the operators are [+,-,/,*] and the numbers are [8,2,7,3,2]
Thus we would be getiing 8+2 =>10-=>3/3=>1*2=>2
Final answer is  2.

Sample Input/Output-2:
input1=i*-t5s-t8h1e4birds
output=35
Explanation Here the operators are [*,-,-] and the numbers are [5,8,1,4]
Thus we would be getting 5*8=>40-1=>39-4=>35
Final answer is 35.

`
package javaapplication10;
import java.util.*;

public class JavaApplication10 {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String s = sc.next();
        s = s.toLowerCase();
        char[] number_arr = new char[s.length()]; int n_index = 0; int n=0;
        char[] operator_arr = new char[s.length()]; int operator_index = 0;int operator=0;
        for(int i=0;i<s.length();i++){
            char curr = s.charAt(i);
            if(curr>='0' && curr<='9'){
                number_arr[n_index++] = curr;
            }
            else if(curr == '-' ||curr == '+'||curr == '/'||curr == '*'){
                operator_arr[operator_index++] = curr;
            }
            else{
                continue;
            }
        }
        System.out.println(Arrays.toString(number_arr));
        System.out.println(Arrays.toString(operator_arr));
//        perform calculation using number_arr[n] operator_arr[operator]
        int val = (int)(number_arr[n++])-48;
        for(int i=0;i<operator_arr.length;i++,operator++){
            
            switch (operator_arr[operator]) {
                case '+':
                    val+=(int)(number_arr[n++])-48;
                    break;
                case '-':
                    val-=(int)(number_arr[n++])-48;
                    break;
                case '/':
                    val/=(int)(number_arr[n++])-48;
                    break;
                case '*':
                    val*=(int)(number_arr[n++])-48;
                    break;
                default:
                    break;
            }
        }
        System.out.println(val);
        
    }
    
}
`