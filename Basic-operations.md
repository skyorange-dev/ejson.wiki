The following is a demonstration of the core operations within this library.

    #include "ejson.h"
    using namespace ejson;

    int main
    {
        // 1. Creation and opening of the json file
        jsonfile test("./test.json"); // If there is no file in this path, it will automatically create a file with only one null value.
        // At this point, test.json:
        //null

        // 2. Access and write operations on the json file

        // (1) Writing an object
        jsonvalue root=tem.GetRootValue(); // Obtain the JSON value of the root element
        root<<EOBJECT; // Write an empty object to the jsonvalue of root
        // At this point, test.json:
        //{}

        // (2) Writing key-value pairs to the object
        root<<NPAIR("hello"); // Now the root has become an empty object. Insert a new key-value pair into this empty object, with the key being "hello".
        // At this point, test.json:
        //{"hello":null}

        // (3) Writing key-value pairs as a string
        root["hello"]<<" ejson!" ; // Write to the key-value pair with key "hello" in the object
        // At this point, test.json:
        //{"hello":" ejson!" }

        // (4) Writing empty values for key-value pairs
        root["hello"]<<NUL; // Write to the key-value pair with key "hello" in the object
        // At this point, test.json:
        //{"hello":null}

        // (5) Writing key-value pairs to the array
        root["hello"]<<EARRAY; // Write an empty array to the "jsonvalue" of the root
        // At this point, "test.json":
        //{"hello":[]}

       // (6) Writing digital key-value pairs to the array
       root["hello"]<<NIPAIR; // Insert a new key-value pair (a new digital key-value pair, which is to be inserted as a tail node) into the v part of the key with the value "hello", which is the array.
       // At this point, test.json:
       //{"hello":[null]}

       // (7) Write an object at the key-value pair where the array digit key is 1
       // Note that the array index starts from 1
       root["hello"][1]<<EOBJECT;
       // At this point, test.json:
       //{"hello":[{}]}

       // 3. Operation for deleting the JSON file
       // The first option

       // (1) Delete a certain field
       // At this point, test.json:
       //{"hello":[{}]}
       //root["hello"][1]<<DELETE; // Just delete the corresponding structure. For example, here we can simply remove the objects within the array.
       // At this point, test.json:
       //{"hello":[]}

       // The second option

       // (2) Delete a part of the structure
       // At this point, test.json:
       //{"hello":[{}]}
       //root["hello"]<<DELETE; // Just delete the corresponding structure. For example, here we can simply remove the unique key-value pair within the object.
       // At this point, test.json:
       //{}

       // 4. Traverse the JSON file
       // (1) Traverse the objects and perform type identification
       root<<NPAIR("xiaoming"); // Insert a new key-value pair with the key being "xiaoming"
       root["hello"]<<" ejson!" ; // Write to the key-value pair with key "hello" in the object
       // At this point, test.json:
       //{"hello":" ejson !" ,"xiaoming": null}

       //struct pair
       //{
       //    std::string k;
       //    jsonvalue v;
       //
       //}
       for (ejson::pair kv; root.Pairs(kv.k, kv.v);) // In the for loop, define the variable ejson::pair. The definition of ejson::pair is as follows
       {
             // Each time the root.Pairs function is called, if the object still has key-value pairs, the corresponding keys and values will be written into a std::pair. If the end of the object is reached during the traversal, it will return false and exit the for loop.

             //enum vtype
             /*{
                    INT, // Integer
                    FLOAT, // Floating point
                    STRING, // String
                    ARRAY, // Array
                    OBJECT, // Object
                    PAIR, // Key-value pair
                    NUL, // Null value
                    ...
             }; */

             if (kv.v.GetVType() == NUL) // Determine the type through the interface. The type definition is as follows
             {
                    printf("I have obtained an empty value. The key is %s\n", kv.k.c_str());
             }
             else if (kv.v.GetVType() == STRING)
             {
                    std::string a;
                    kv.v >> a;
                    printf("I have obtained a string: %s, with the key as %s\n", a.c_str(), kv.k.c_str());
             }


       }
       // Final printed result:
       // I have obtained an empty value. The key is xiaoming
       // I have obtained a string:  ejosn!, with the key as hello

       // (2) Traverse the array
       root["hello"]<<EARRAY;
       root["hello"]<<NIPAIR;
       root["hello"]<<NIPAIR;
       root["hello"][2]<<"orange";
       // At this point, test.json:
       //{"hello":[null,"orange"],"xiaoming": null}

       //struct ipair
       //{
       //    int k;
       //    jsonvalue v;
       //
       //}
       for (ejson::ipair kv; root["hello"].IPairs(kv.k, kv.v);) // In the for loop, define the variable ejson::ipair. The definition of ejson::ipair is as follows
       {
             // Each time the root.IPairs() function is called, if the object still has key-value pairs, the corresponding keys and values will be written into std::ipair. If the end of the object is reached during the traversal, false will be returned and the for loop will be exited.


            if (kv2.v.GetVType() == NUL)
            {
                  printf("I have obtained an empty value. The key is %d\n", kv.k);
            }
            else if (kv2.v.GetVType() == STRING)
            {
                  std::string a;
                  kv2.v >> a;
                  printf("I have obtained a string: %s, with key as %d\n", a.c_str(), kv.k);
            }


       }
       // Final printed result:
       // I have obtained an empty value. The key is 1
       // I have obtained a string: orange, with key as 2

       // 5. File saving
       // When you make changes to the jsonfile, you only perform operations on the string buffer and do not actually write to the file. If you want to actively write to the file, you can manually call the two types of interfaces.
       //root.Flush(); or root["hello"].Flush(); ...
       //test.Flush();
       // Both of the above types of interfaces are used to flush the only file buffer used by the underlying layer to the file.



       return 0; // The jsonfile is an RAII object. It automatically writes the modified content to the file when the object's lifecycle ends.
    }