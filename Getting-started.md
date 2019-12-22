<h4>Xamarin.Forms:</h4>

```csharp
public ImageSource Source { get; set; }
public ICommand ButtonCommand => new Command(async () =>
{
    byte[] data = await ImageEditor.Instance.GetEditedImage();
    if (data != null)
        Source = ImageSource.FromStream(() => new MemoryStream(data));
});
```