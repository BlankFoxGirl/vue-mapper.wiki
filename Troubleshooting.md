# Troubleshooting

### Map not displaying.

- Check your API key. Make sure it's valid and exists, ensure you are correctly passing it through to the Vue Component via a property.

- Ensure the Vue Component's parent element has a specified height. The Vue Component will automatically take up 100% available width and height of its parent element, so do consider using the parent element as an explicit container.