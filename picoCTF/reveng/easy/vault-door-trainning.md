## Challenge description
We have this java code:

```java
import java.util.*;

class VaultDoorTraining {
    public static void main(String args[]) {
        VaultDoorTraining vaultDoor = new VaultDoorTraining();
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter vault password: ");
        String userInput = scanner.next();
    String input = userInput.substring("picoCTF{".length(),userInput.length()-1);
    if (vaultDoor.checkPassword(input)) {
        System.out.println("Access granted.");
    } else {
        System.out.println("Access denied!");
    }
   }
    public boolean checkPassword(String password) {
        return password.equals("w4rm1ng_Up_w1tH_jAv4_0009yrGMeEp");
    }
}
```

---

# Analysis

The program asks the user for a password and then it does a check:

```java
if (vaultDoor.checkPassword(input)) {
        System.out.println("Access granted.");
    } else {
        System.out.println("Access denied!");
    }
```

So it uses this function `checkPassword` to check if the password is right or wrong:

```java
public boolean checkPassword(String password) {
        return password.equals("w4rm1ng_Up_w1tH_jAv4_0009yrGMeEp");
    }
```

Here we see that the valid password is: `w4rm1ng_Up_w1tH_jAv4_0009yrGMeEp`

We would just have to wrap it in picoCTF{} and submit it.
