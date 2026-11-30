# Create a Work Order
In this exercise we will add the ability to create a new work order

## Building the UI
### Creating the Form Component
Add another file to the `components/workorders` folder called `CreateWorkOrder.jsx` with the following code:
``` javascript
import { useEffect, useState } from "react";
import { getBikes } from "../../managers/bikeManager";
import { Button, Form, FormGroup, Input, Label } from "reactstrap";

export default function CreateWorkOrder({ loggedInUser }) {
  const [description, setDescription] = useState("");
  const [bikeId, setBikeId] = useState(0);
  const [bikes, setBikes] = useState([]);

  const handleSubmit = (e) => {
    e.preventDefault();
    const newWorkOrder = {
      bikeId,
      description,
    };

    console.log(
      `new work order submitted: ${newWorkOrder.description}, bikeId: ${newWorkOrder.bikeId}`,
    );
  };

  useEffect(() => {
    getBikes().then(setBikes);
  }, []);

  return (
    <>
      <h2>Open a Work Order</h2>
      <Form>
        <FormGroup>
          <Label>Description</Label>
          <Input
            type="text"
            value={description}
            onChange={(e) => {
              setDescription(e.target.value);
            }}
          />
        </FormGroup>
        <FormGroup>
          <Label>Bike</Label>
          <Input
            type="select"
            value={bikeId}
            onChange={(e) => {
              setBikeId(parseInt(e.target.value));
            }}
          >
            <option value={0}>Choose a Bike</option>
            {bikes.map((b) => (
              <option
                key={b.id}
                value={b.id}
              >{`${b.owner.name} - ${b.brand} - ${b.color}`}</option>
            ))}
          </Input>
        </FormGroup>
        <Button onClick={handleSubmit} color="primary">
          Submit
        </Button>
      </Form>
    </>
  );
}

```
- This component logs the form data to the console rather than submitting it to the database. we'll add the logic for submitting to the API later. 

### Routing
In `ApplicationViews.jsx`, import the new component at the top of the file, then replace the `workorders` route with these routes:
>ApplicationViews.jsx
``` jsx
import CreateWorkOrder from "./workorders/CreateWorkOrder";
```
``` jsx
<Route path="workorders">
    <Route
    index
    element={
        <AuthorizedRoute loggedInUser={loggedInUser}>
            <WorkOrderList />
        </AuthorizedRoute>
    }
    />
    <Route
    path="create"
    element={
        <AuthorizedRoute loggedInUser={loggedInUser}>
            <CreateWorkOrder />
        </AuthorizedRoute>
    }
    />
</Route>
```
- The Route group create two routes for `workorders`. The route marked `index` will match to `workorders` with no extra url segments. The create route will match `/workorders/create`. 

Let's add a link to the form in the list component. Import `Link` at the top of the file, then add the link below the heading:
>WorkOrderList.jsx
``` javascript
import { Link } from "react-router-dom";
```
``` javascript
<h2>Open Work Orders</h2>
<Link to="/workorders/create">New Work Order</Link>
//... rest of component omitted
```
You should be able to test navigating to the form and filling it out. Check the console for confirmation that the form is collecting data. 

## Creating the Endpoint
The previous exercise introduced `InitiatedByUserProfileId` on `WorkOrder`, but nothing sets it yet. Whoever is logged in and submitting the form is the employee that opened the work order, so the endpoint can look that employee up the same way `AuthController.Me()` does: using the `NameIdentifier` claim from the cookie to find the matching `UserProfile`.

Add these `using` directives to the top of `WorkOrderController.cs`:
``` csharp
using System.Security.Claims;
using BiancasBikes.Models;
```
Then add this method to the `WorkOrderController` class:
``` csharp
[HttpPost]
[Authorize]
public IActionResult CreateWorkOrder(WorkOrder workOrder)
{
    string identityUserId = User.FindFirstValue(ClaimTypes.NameIdentifier);
    UserProfile initiatingEmployee = _dbContext.UserProfiles.SingleOrDefault(up => up.IdentityUserId == identityUserId);

    workOrder.DateInitiated = DateTime.Now;
    workOrder.InitiatedByUserProfileId = initiatingEmployee.Id;
    _dbContext.WorkOrders.Add(workOrder);
    _dbContext.SaveChanges();
    return Created($"/api/workorder/{workOrder.Id}", workOrder);
}
```
- This endpoint will map to a `POST` request with the url `/api/workorder`. 
- The client never sends `InitiatedByUserProfileId` in the request body. The API determines it from who is logged in, the same way it determines `DateInitiated` on its own, so that a user can't claim a work order was opened by someone else.

## Using the Endpoint in the UI
Add another function to the `workOrderManager`:
>workOrderManager.js
``` javascript
export const createWorkOrder = (workOrder) => {
  return fetch(_apiUrl, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify(workOrder),
  }).then((res) => res.json());
};
```

Finally, use that API access function in the `CreateWorkOrder` component. Add these imports at the top of the file, then update the component:
> CreateWorkOrder.jsx
``` javascript
import { useNavigate } from "react-router-dom";
import { createWorkOrder } from "../../managers/workOrderManager";
```
``` javascript
const navigate = useNavigate();

  const handleSubmit = (e) => {
    e.preventDefault();
    const newWorkOrder = {
      bikeId,
      description,
    };

    createWorkOrder(newWorkOrder).then(() => {
      navigate("/workorders");
    });
  };
```

There is nothing new here. Go ahead and test the create feature to see that the new work order gets added to the list of work orders. 

Up Next: [Data Validation with Data Annotations](./biancas-10-validation.md)