•	Let’s modify our “DialogBoxTest” script to the following one that has given below.
•	That’s it, just hit on the play button on the unity editor and you will see a “2 – Button” Dialog box ha just created in the scene. Now try to create a “3 – Button” dialog box.

```C#
using UnityEngine;
using UnityEngine.Events;
using System.Collections;
using System.Collections.Generic;

public class DialogBoxTest : MonoBehaviour {

    void Start(){

        /*
            Keeping an initial delay so 
            the settings get time to finish 
            its configuration
        */
        StartCoroutine (CreateCustomDialogBox());
    }

    public IEnumerator CreateCustomDialogBox(){

        yield return new WaitForSeconds (1.0f);

        UIDialogBox.Instance.CreateCustomDialogBox2B (
            "Premium User",
            "Get your premium skin in 1$",
            "Purchase",
            new UnityAction (Purchase),
            "Cancel",
            null
        );
    }

    public void Purchase(){

        Debug.Log ("Purchase Succesful");
    }

    public void Restore(){

        Debug.Log ("Restore Purchase Succesful");
    }

    public void Cancel(){

        Debug.Log ("Purchase Cancel");
    }
}
```
***