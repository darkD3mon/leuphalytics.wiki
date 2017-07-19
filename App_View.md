# General

* each "bigger" element implementation should be done via function in UI init method
* outsourcing via @Autowired
* always use "addComponent" for each UI element

# LeuphalyticsUI

Base package
initialization of UI with Vaadin

## addDashboard
calls getMatchListForUser

## addLayout
first method overall

## setupLayout
vertical or horizontal


## Jonas Mitschriften
https://www.youtube.com/watch?v=tnVKN25dIm8

1. Spring initializer:
    Pick dependencies:
      e.g: Database,
          Vaadin etc.


2. Create UI Class extends UI:
    Annotate with:
    @SpringUI

    Optional:
    @Theme(VAADIN THEME YOU WANT TO USE)

    Functions:
      IS CALLED ONCE WHEN THE USER ACCESSES THE VAADIN APPLICATION:
        Use it to build UI and split into methods:
          e.g. setupLayout():
              addActionButton();

    Example:
          @SpringUI
          public class MyUI extends UI {

          private VerticalLayout layout;

              @Override
              protected void init(VaadinRequest vaadinRequest) {
              	/*initialize UI elements
              	 * 	Buttons
              	 * 	Big elements
              	 * 	etc.
              	 * */
              	setupLayout();
              	addHeader();
              	addDashboard();
              }

          	private void addDashboard() {
          		// TODO Auto-generated method stub

          	}

          	private void addHeader() {
          		// TODO Auto-generated method stub

          	}

          	private void setupLayout() {
          		// TODO Auto-generated method stub

          	}
          }

Layout:
  One layout per site.
  Layouts can be added to the main layout.

    Vertical layout:
        Stacks all the elements on top of each other

        Example:
          VerticalLayout layout = new VerticalLayout();
          setContent(layout);

    Horizontal layout:
        Stacks all the elements next to each other;

        Example:
          HorizontalLayout layout = new HorizontalLayout();
          setContent(layout);

    Center:
        Center the components:

        Example:
          layout.setDefaultComponentAlignment(Alignment.MIDDLE_CENTER);

Content:
    SetContent():
        Everything we put into this will be displayed.

        Example:
          Initialize:
            setContent(layout);
          Add elements to layout:
            layout.addComponent(header);

    addComponent():
        Add single UI Element, layouts to layout.

        Example:
          layout.addComponent(header);

        Example: (Add layout to main layout)
          HorizontalLayout formLayout = new HorizontalLayout();
          ...
          layout.addComponent(formLayout);

    addComponents():
        Add multiple UI Elements, layouts to layout.

          Example:
            layout.addComponents(header, button1, text);


UI Elements:
    UI Element Label setzen. Müssen immer dem Content hinzugefügt werden

    Label

        Example:
          Label header = new Label("Leuphalytics");
          header.addStyleName(ValoTheme.LABEL_H1);
          layout.addComponent(header);

    TextField

        Example:
          TextField text = new TextField();
          layout.addComponent(text);

    Button

        Example:
          Button button1 = new Button("Hey boy");
          layout.addComponent(button1);

Styling:
    Give Elements the style from the THEME:

        Example:
          header.addStyleName(ValoTheme.LABEL_H1);
          button1.addStyleName(ValoTheme.BUTTON_PRIMARY);

    Set Spacing:

        Example:
          header.setSpacing(true);

    Set Size:

        Example:
          header.setSizeUndefined();

    Set width:

        Example:
          layout.setWidth("80%");

    Set Expand Ratio (how much will the element expand):

        Example:
          layout.setExpandRatio(header, 1);

    Set Icon for Element:
        button1.setIcon(FontAwesome.PLUS);



