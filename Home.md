## Redux-saga-area: 

> All redux-area related docs (wiki's) will be placed at one site!!

But for now, will its still in a semi experimental state some short description will be found her

### Saga method naming 

To make it clear what is `properties` and what is `methods` redux-saga-area (and normal redux-area),
will change the name of `rootReducer()` to `getRootReducer()`.

The redux-saga-area introduced both `rootSaga` and `getSagaRegistrations`.
They has both been remove in favor of `getSagas()`

> Now its only: area.getRootReducer() and area.getSagas()

### Dependency chain

When working with saga logic, you dont normally have problems with file/module dependency chain,
due to the fact that you normally only work with "string" action name and some times TS interfaces for
the action.

But we wont to make it easy to use Redux-saga-area and to "listen" to other "action" created from other areas.

This have the drawback of potential circular references.

This happens when the logic for a saga, want to use an area action in another area. 
Typescript analytic dont have this problem, but in run time the referenced area-action is undefined 
(This is because its not initialised at the point in time we try to reference it)


```ts
// Other area (Not UserArea) that wants to know about actions in UserArea
area.listen(
   loadUser.success, // <- Depending on load chain, loadUser can be undefined at run time!
   function* (action) {
      yield put(updateName(action.user.name))
   }
)
```

One way of solving this is to make the area independent, by using some kind of event system,
but this again requires a lot of boilerplate which we try to avoid in redux-area.

You can alway write a custom saga and use the interface and name, but redux-area creates the name at runtime,
to make it easier, so the solution is to ensure that the name is created by wrapping it in a function, 
and wait with the function call until saga registration is done in the Store:
```ts
function* myCustomSaga(action typeof loadUser.success.type){
   yield updateName(action.user.name)
}

function* AppRootSaga() {
   yield all([
      ...FoxAreaSagas,
      ...UserAreaSagas,
      ...MyAreaSagas,
      takeEvery(loadUser.success.name, myCustomSaga)
   ])
}

```

To fix this and make it as easy as possible to write saga's without the warring of dependencies,
a new registration system is created, that takes a function for the Action, instead of just the action.

> It's recommended to not export the `rootReducer` and the `sagaRegistrations`, but simple export the Area instead


```ts
// Other area (Not UserArea) that wants to know about actions in UserArea
area.listen(
   () => loadUser.success, // <- By making it into a function, loadUser will exist correct at Saga registration run time.
   function* (action) {
      yield put(updateName(action.user.name))
   }
)
```
configure file:
```ts

export interface IStoreState {
   myArea: IMyAreaState
   fox: IFoxState
   user: IUserState
}

// Combined different areas into the store root reducer
const rootReducer = combineReducers({
   myArea: MyArea.getRootReducer(),
   fox: FoxArea.getRootReducer(),
   user: UserArea.getRootReducer()
})

function* AppRootSaga() {
   yield all([
      ...FoxArea.getSagas(),
      ...UserArea.getSagas(),
      ...MyArea.getSagas()
   ])
}

```




 