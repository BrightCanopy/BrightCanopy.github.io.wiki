There are no Windows registry keys to persist. 

We will capture and overlay the following paths for each session (not exceptions below):

    C:\Users\Mainframe2\AppData\Roaming\Firestorm_x64\*
    C:\Users\Mainframe2\AppData\Local\Firestorm_x64\*.inv.gz

    C:\Users\Mainframe2\AppData\Roaming\Secondlife\*
    C:\Users\Mainframe2\AppData\Local\SecondLife\*.inv.gz

**Note:** The wildcard is necessary because chat logs are stored in directories at this level named for the Resident and we want to preserve those. **Do not** retain anything except *.inv.gz in the Local path or the overlay will grow too large.

**Note** these important exceptions.These directories are **excluded**:

    C:\Users\Mainframe2\AppData\Roaming\Firestorm_x64\browser_profile
    C:\Users\Mainframe2\AppData\Roaming\Firestorm_x64\logs

    C:\Users\Mainframe2\AppData\Roaming\Secondlife\browser_profile
    C:\Users\Mainframe2\AppData\Roaming\Secondlife\logs

(We may want to grab application logs for debugging someday, but we don't need to persist them for users.)

