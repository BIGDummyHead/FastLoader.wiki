A Variable is represented as a Property or a Field. 

This is only returned by the UtilityHandler, you can get and set different values with a T which you can see the methods below.

To retrieve the value of the Property/Field we use:

* GetValue<T>() - Returns the T

To set the values of the Property/Field we use

* SetValue<T>(T val) - Sets the value with T

Uses Here:

                   Variable intField = instance.GetVariable("intField");

                   int i = intField.GetValue<int>();

                   //to set our int i

                   intField.SetValue<int>(10);

                   Console.WriteLine(intField.GetValue<int>()); //writes 10 to the console