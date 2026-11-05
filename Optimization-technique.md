Optimization technique 1. Directly write large chunks of JSON strings

    #include "ejson.h"

    int main()
    {
        ejson::jsonfile root("./test.json");
        // At this point, test.json:
        //null
        std::string tem("[");
        // Concatenate the strings you want to directly write into at the beginning
        tem+="{\"name":\"zhangshan\",\"id\"=1}";
        tem+="{\"name":\"xiaoming\",\"id\"=2}";
        tem+="{\"name\":\"lishi\",\"id\"=3}";
        tem+="]";
        root<<JSTRING(tem.c_str()); // Write to the root using JSTRING
        // At this point, test.json:
        //[{\"name":\"zhangshan\",\"id\"=1},{"name":"xiaoming","id"=2},{"name":"lishi","id"=3}]
        // Compared to writing each field separately, writing a large chunk of JSON string directly is the most efficient approach, because the underlying essence of ejson is to operate on string sequence lists.

        return 0;
    }

Optimization Tip 2. Cache the jsonvalue node

    #include "ejson.h"

    int main()
    {
        ejson::jsonfile root("./test.json");
        // At this point, test.json:
        //null
        std::string tem("{"list"=[");
        // Concatenate the string you want to directly write into at the beginning.
        tem+="{\"name":\"zhangshan\",\"id\"=1}";
        tem+="{\"name":\"xiaoming\",\"id\"=2}";
        tem+="{\"name\":\"lishi\",\"id\"=3}";
        tem+="{\"name\":\"xiaohong\",\"id\"=4}";
        tem+="{\"name\":\"xiaozhang\",\"id\"=5}";
        tem+="]}";
        root<<JSTRING(tem.c_str()); // Write to the root using JSTRING
        // At this point, test.json:
        //{"list"=[{\"name":\"zhangshan\",\"id\"=1},{"name":"xiaoming","id"=2},{"name":"lishi","id"=3},{name":"xiaohong","id"=4},{name":"xiaozhang","id"=5}}

        // 1. No caching of access
        //std::string out;
        //for(int i=0;i<5,i++)
        //{
        //  root["list"][i+1]["id"]=i+2; // This way, every time we access, we have to start from the beginning of the ordered list of JSON strings, which results in extremely low efficiency.
        //}
        //

        // 2. Cache Access
        std::string out;
        jsonvalue list= root["list"];
        for(int i=0;i<5,i++)
        {
           list[i+1]["id"]=i+2; // By caching the nodes where the key-value pairs of the list are located in advance, we can directly search from the location of the list, which leads to higher efficiency.
           // Cache expiration
           // 1. The cache will not expire in a read-only environment, but the cache nodes may expire if a write operation is performed.
           // 2. For a cache parent node root[a][b], if only a certain branch of root[a][b] is written to, such as root[a][b][c], then its parent node will not expire.
        }
        //

        return 0;
    }