If you project was using one of the old standard AreaBase, you can just copy them from there:

```ts

export var SimpleAreaBase = (baseName = "App") => new AreaBase({
   baseNamePrefix: "@@" + baseName,
   addNameSlashes: true,
   addShortNameSlashes: true,
   baseState: {},
   baseActionsIntercept: (/*{ actionName }: ActionCreatorInterceptorOptions*/) => ({/*actionName*/ }), // simple action don't add actionName
})



export var FetchSagaAreaBase = (baseName = "App") => new AreaBase({
   baseNamePrefix: "@@" + baseName,
   addNameSlashes: true,
   addShortNameSlashes: true,
   baseState: {
      loading: false,
      loadingMap: {},
      error: undefined,
      errorMap: {},
      errorMessage: ''
   } as IFetchAreaBaseState,
   baseFailureAction: (error: Error) => ({ error }),
   baseFailureProducer: ((draft, { error, actionName }) => {
      draft.error = error
      draft.errorMessage = error.message
      draft.errorMap[actionName] = {
         error,
         message: error.message,
         count: draft.errorMap[actionName] ? draft.errorMap[actionName].count + 1 : 1,
         currentCount: draft.errorMap[actionName] ? draft.errorMap[actionName].count + 1 : 1
      }
   }),
   baseActionsIntercept: ({ actionName }: ActionCreatorInterceptorOptions) => ({
      actionName
   }),
   baseInterceptors: {
      "Request": [(draft, { actionName }) => {
         draft.loading = true
         draft.loadingMap[actionName] = true
      }],
      "Success": [(draft, { actionName }) => {
         draft.loading = false
         draft.loadingMap[actionName] = false
         if (draft.errorMap[actionName]) {
            draft.errorMap[actionName].currentCount = 0
         }
      }],
      "Failure": [(draft, { actionName }) => {
         draft.loading = false
         draft.loadingMap[actionName] = false
      }]
   }
})

```