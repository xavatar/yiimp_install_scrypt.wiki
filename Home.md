### Welcome to the yiimp_install_scrypt wiki!

**Error YIIMP : ERROR HTTP_UNAUTHORIZED**<br />
Solution : In most of the cases, error in file coin.conf

**Error Payout : error -1: json value is not a boolean as expected** <br />
Solution : Edit /var/web/yaamp/core/backend/payment.php and On line 57 you will need to add : $coin->symbol == 'XXX'

**Question : I would like to run one port for each coin on the same algo**<br />
Answer : It's very easy to have some port on the same algo.
Example with scrypt, just copy scrypt.conf to scrypt2.conf, change the port, and start the stratum with run.sh scrypt2
and modify the port on the blocknotify line of coin.conf
But the modified algo doesn't appear on yiimp with the good port, it requires a lot of modification of yiimp to do that.
There may be a tutorial but I have not found it.

**Question : How to stop a coin daemon ?**<br />
Answer : 3 way =>
* in yiimp => coin console => stop
* if u have daemon-cli => sudo ./daemon-cli stop
* if u dont have daemon-cli => sudo ./daemon stop
replace daemon by the name of daemoncoin

**Question : How to leave a screen ?**<br />
Answer : CTRL + A (press once) then CTRL + D (press once)

