Custom Membership Provider integration in Sitefinity
==========================
Sitefinity supports out of the box integration with custom membership providers. This allows developers to authenticate their users against custom user stores instead of the default membership provider, that comes with Sitefinity.

The given example is a fully functional implementation of the standard SqlMembershipProvider with support for evaluating basic queryable expressions. The example is used to demonstrate how developers can integrate their custom membership provider in Sitefinity.

## Overview
Throught the code of Sitefinity, there are various queries against the UserManager class that query the Users entity. For example there are queries in the likes of UserManager.GetManager(). GetUsers().Where(x => x.Username == “Martin”).ToList(). This Queryable expression needs to be translated to the membership provider, so that it can fetch only those users which match the filter in the where clause. 

When we look at the MembershipProvider class we can see the method GetAllUsers(int pageIndex, int pageSize, out int totalRecords), which supports fetching paginated data only. Any sorting or filtering is not supported. So the question here is – How can we fetch filtered, ordered and paged data from our custom membership provider?

## IBasicQueryExecutor
Sitefinity exposes an interface - IBasicQueryExecutor which has one method – “Execute” and has one input Parameter of type QueryArgs. This method is invoked when all of the data such as paging, filtering and sorting has been gathered from the queryable expression and is awaiting to be processed. The QueryArgs parameter holds the accumulated data. In order to make use of this functionality, you have to decorate your custom membership provider to inherit from this interface.

## Prerequisities
* A custom membership provider
* Sitefinity 8.0 or above

#API Overview
The QueryArgs type has several properties which hold the accumulated data from the Linq query expression. Following are more details on the specifics of each property of the QueryArgs object.

##PagingArgs
This property has two sub-properties – Skip and Take. These both hold the values passed to the Skip and Take methods when executed against an IQueryable object. For example the following query:

...GetUsers().Where(..).Skip(skipVal).Take(takeVal).ToList().

will set the Skip and Take property of the PagingArgs to skipVal and takeVal correspondingly. If Skip or Take are not called than these values will be set to null.
Note that the call to Skip and Take methods should be made only once in a single query. Calling Skip and Take more than once will throw a NotSupportedException. Moreover the order in which they are supplied is not taken into account.

## OrderArgs
This property is responsible for holding the OrderBy clause, supplied to the method. It has two properties – MemberName and Direction, which represent the member, by which to order and the direction (descending, ascending). For example the following query:

...GetUsers().Where(..).Skip(skipVal).Take(takeVal).OrderBy(x => x.Username).ToList().

will set the MemberName to “Username” and Direction to “Ascending”. If the query were to hold OrderByDescending instead of OrderBy, than the direction will be set to “Descending”. Here again the order doesn’t matter and only one OrderBy query may be executed.

##Filters
This property holds the filters specified in the Where clause. Here the support for the different queries in the Where clause is limited to the following examples:

..GetUsers().Where(x => x.Username == “test”)

..GetUsers().Where(x => x.Username == “test” && x.Email == “test@test.com” && ...)

Note that only the && clause us supported.Any other clause will trigger a NotSupportedException. You can have as many Where clauses as you want:

..GetUsers().Where(x => x.Username == “test”).Where(x => x.Email == “test@test.com”)

The filters will be populated in the Filters collection. Each filter consists of a Member object (which holds the MemberName and Action – details on Action follow), an Action(which holds the operator) and a Value(holds the compared value). In the above example those would be mapped to “Username”, “Equals” and “test”.

##String Filters
In order to filter by a string value Sitefinity supports the following string operations – Contains, StartsWith, EndsWith, Equals. Examples for such queries are:

..GetUsers().Where(x => x.Username.StartsWith(“test”))

..GetUsers().Where(x => x.Username. EndsWith (“test”))

..GetUsers().Where(x => x.Username. Contains (“test”))

Here the filter will be populated with Username for Member, StartsWith/EndsWith/Contains for Action  and the value will be “test”. 
The Member property exposes two sub properties – Name and Action. Name is the name of the member on which the filter should be executed. Action is special – it holds the name of the last executed method on the property. For example:

..GetUsers().Where(x => x.Username.ToUpper(). Contains (“test”)). 

Here the Action will be populated with ToUpper to indicate that the username should be compared with uppercase.

##Enumerable Filters
Sitefinity also supports the Enumerable Contains filter, which means you can compare the value of a property with a predefined list of variables. For example:

var userIds = new Guid[] { Guid.Parse("5498325D-1F86-4151-848E-77E143A0369C"), Guid.Parse("CFE8F05D-24DB-4756-8209-9EECCE44A1D1") };

..GetUsers().Where(x => userIds. Contains (x.Id)). 

Here the Member.Name property is populated with “Id”, the Action is Contains and the value is the usersIds collection. The same example can be represented with the Username property:

var usernames = new string[] { “admin1”, “admin2” };

..GetUsers().Where(x => usernames.Contain(x.Username))

##Additional supported methods
The methods First, FirstOrDefault are supported and are represented using pagination. For example the following two queries are identical:

GetUsers().Where(x => x.Username.StartsWith(“test”)).FirstOrDefault();

GetUsers().Where(x => x.Username.StartsWith(“test”)).Take(1).ToList();

The same goes for the Methods Single or SingleOrdefault, but in this case the Take parameter is set to 2, because of the way the Single method works. The difference here is that if there is more than one match, the Single Method will throw an Exception.

GetUsers().Where(x => x.Username.StartsWith(“test”)).SingleOrDefault();

GetUsers().Where(x => x.Username.StartsWith(“test”)).Take(2).

##LastAction
The last action property represents the last executed method on the query. For now the following methods (alongside the above mentioned ones) are supported – Any and Count.
LastAction will be populated with “Count”, when the query ends with the Count() method. For example:

GetUsers().Where(x => x.Username.StartsWith(“test”)).Count()

Any filters specified as predicates in the Count method will be added to the fiters collection. For example :

GetUsers().Where(x => x.Username.StartsWith(“test”)).Count(x => x.Email.Contains(“test@test”)) 

will result in an additional Filter with a Member.Name property = “Email”, Action - "Contains" and Value - “test@test”. 

The same logic will be applied for the method Any(). When the query does not end with the previously mentioned methods, the LastAction property will be populated with the value “List”.

##QueryType

Represents the return type of the query. For example 

..GetUsers().Take(2).ToList() will set the QueryType to IQueryable<User>

..GetUsers().Count() will set the query type to int

..GetUsers().First() will set the query type to User


