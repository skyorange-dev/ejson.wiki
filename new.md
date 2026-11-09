    enum vtype
	{
		INT,//Integer
		FLOAT,//Floating point
		STRING,//String
		ARRAY,//Array
		OBJECT,//Object
		NUL,//Null value
		DEL,//Delete
		EARRAY,//Empty array
		EOBJECT,//Empty object
		NIPAIR//New numeric key-value pair
	};

    class jsonvalue
	{
              ...
	public:
        //Default Construction
		jsonvalue() = default;

        //Type determination, return vtype
		vtype GetVType();

	    //Obtain the number of elements in the array
		size_t GetArraySize();

        //Obtain the number of elements in the object
		size_t GetObjectSize();

		//Attempt to access the array element. If successful, return true along with the corresponding JSON value at that position; otherwise, return false.
		std::pair<bool, jsonvalue> TryAccess(const int& index);

        //Try to access the object element. If successful, return true along with the corresponding JSON value at that position; if unsuccessful, return false.
		std::pair<bool, jsonvalue> TryAccess(const char* key);

		//Traverse the elements in the array and use ejson::ipair. Each time it is called, one element is taken from the array. If the operation is successful, it returns true; if it fails (such as reaching the end of the array), it returns false.
		bool IPairs(int& key, jsonvalue& value, int step_length = 1);

        //Traverse the elements in the object and use ejson::pair. Each time it is called, one element is taken from the array. If the operation is successful, it returns true; if it fails (such as reaching the end of the array), it returns false.
		bool Pairs(std::string& key, jsonvalue& object);

		//Read JSTRING
		jsonvalue& operator>>(const char** data);

        //Read the string
		jsonvalue& operator>>(std::string& data);

        //Read integer value
		jsonvalue& operator>>(int& data);

        //Read floating-point number
		jsonvalue& operator>>(double& data);

		//Write integer value
		jsonvalue& operator<<(const int& data);
              
        //Write string
		jsonvalue& operator<<(const char* data);
 
        //Write to JSTRING
		jsonvalue& operator<<(const char** data);

        //Write floating-point number
		jsonvalue& operator<<(const double& data);

        // Delete (DEL), set to null (NUL), insert a new array node (NIPAIR), empty array (EARRAY), empty object (EOBJECT)
		jsonvalue& operator<<(const vtype& data);

        //Insert a new object node, in conjunction with macro NPAIR
		jsonvalue& operator<<(const pair& data);

		//Accessing object elements
		jsonvalue operator[](const char* key);

		//Accessing array elements
		jsonvalue operator[](const int& index);

        //Refresh the data in the file buffer of the corresponding jsonfile and write it back to the file.
		void Flush();

	        ...
	};

    //Used in conjunction with PAIRS
    struct pair
	{
		pair() = default;
		pair(const char* str)
			:k(str)
		{

		}
		std::string k;
		jsonvalue v;
	};

    //Used in conjunction with IPAIRS
    struct ipair
	{
		int k=0;
		jsonvalue v;
	};

    #define NPAIR(key) ejson::pair(key)//New key-value pair
    #define JSTRING(key) ((const char**)(key))//jstring

    class jsonfile
	{
                ...
	public:
        //Create a buffer for the jsonfile, with an initial value of null
		jsonfile();
                
        //Read the JSON file at the corresponding path to build the file buffer. If there is no file at the path, create a new file that is only null.
		jsonfile(const char* path);
    
        //Obtain the JSON value of the root node
		jsonvalue GetRootValue();

        //Clear the file buffer and reset it to null
		void Clear();
                
        //Refresh the data in the file buffer of the corresponding jsonfile and write it back to the file.
		void Flush();

        //RAII. If the file is modified, the object will automatically flush the updated data back to the file when it is released.
		~jsonfile();
	...
	};