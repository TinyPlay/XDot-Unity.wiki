## Presenter
The Presenter class - it's an analog of controller from MVC architecture, but in the MVP - Presenter initialize models and views and generate links between whem. In the XDot Framework you must provide from Presenter to View only constructor data and use events for the messaging between Triade parts or with other Presenters.

The presenter class don't use Mono and may be initialized with constructor.

**Simple Presenter Sample:**
```csharp
using System;
using UnityEngine;
using XDot.ContentLoader;
using XDot.Core;
using XDot.Events;
using XDot.Handlers;

internal class MyPresenter : BasePresenter
{
    public struct Context : IContext { } // Presenter Context
    private Context _context; // Current Presenter Context

    private GameObject _myViewObject;

    public MyPresenter(Context context) : base(context)
    {
        // Initialize Our Model
        MyModel simpleModel = new MyModel();
        SetModel(simpleModel);
        LoadModel<MyModel>(Application.persistentDataPath+"/MyModel.dat", handler =>
        {
            Debug.Log($"Failed to load Our Model. {handler.Message}");
        });

        // Load View
        LoadView("Demo/MyView", LoaderType.Resources, OnViewLoaded, handler => throw new Exception($"Failed to load Our View. {handler.Message}"));
    }

    private void OnViewLoaded(GameObject viewObject)
    {
        // Initialize Loaded Prefab
        _myViewObject = GameObject.Instantiate(viewObject);
        
        // Setup Our View
        MyView myView = _myViewObject.GetComponent<MyView>();
        myView.SetContext(new MyView.Context
        {
            // Here we can setup basic view context (like a constructor)
        });
        SetView(myView);
    }
}
```

## View
All views in the XDot Framework based on MonoBehaviour classes, but you need to inherit BaseView class. BaseView class contains simple methods to provide views functionality.

**Simple View Example:**
```csharp
using System;
using XDot.Core;
using XDot.Events;

internal class MyView : BaseView
{
     public struct Context : IContext
     {
          // Here you can put the View Context
     }
     private Context _context; // Current View Context

     public void SetContext(Context context)
     {
         _context = context; // Setup Current View Context

         // Here we can initialize some Events
     }

     private void OnDestroy()
     {
         // Don't forgot about events unbinding
     }
}
```

## Model
In the **XDot Framework** all models are passive. It's mean, what your models only contain data without any methods.

**Model Example:**
```csharp
using UnityEngine;
using XDot.Core;

[System.Serializable]
internal class MyModel : BaseModel
{
    // Here we put model data
    public string ModelData = "";
}
```

And of course you can load / save model using Data Loader Classes:
```csharp
EncryptedDataLoader<MyModel> dataLoader = new EncryptedDataLoader<MyModel>("PathToModelAtDevice");
MyModel model = dataLoader.LoadData((MyModel)_currentModel);
```