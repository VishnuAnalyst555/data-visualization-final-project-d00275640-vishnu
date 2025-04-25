from shiny import App, ui, render
import pandas as pd
import matplotlib.pyplot as plt

# Load the data
data = pd.read_csv("cyberthreat_clean.csv")

# Define the UI using `page_navbar`
app_ui = ui.page_navbar(
    # Landing Page
    ui.nav_panel("Landing",
        ui.tags.style("""
            body {
                font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            }
            .landing-container {
                display: grid;
                grid-template-columns: 2fr 1fr;
                gap: 40px;
                align-items: center;
                background-color: #001f3d;  /* Dark Blue */
                color: white;
                padding: 40px;
            }
            .landing-text {
                padding: 20px;
            }
            .landing-image img {
                max-width: 100%;
                border: 2px solid #FFFF33;
                border-radius: 12px;
            }
            /* Section Specific Styles */
            .intro-text {
                color: #FFFF00;  /* Fluorescent yellow */
            }
            .highlights-text {
                color: #FF6347;  /* Tomato */
            }
            .who-text {
                color: #32CD32;  /* Lime green */
            }
            .impact-text {
                color: #1E90FF;  /* Dodger blue */
            }
        """),
        ui.div(
            {"class": "landing-container"},
            ui.div(
                {"class": "landing-text intro-text"},
                ui.h1("🌐 Global Cybersecurity Threats Dashboard (2015–2024)"),
                ui.p("Welcome to the Global Cybersecurity Threats Dashboard, an interactive and data-driven platform built to empower researchers, analysts, and cybersecurity professionals with crucial insights into the evolving threat landscape from 2015 to 2024.")
            ),
            ui.div(
                {"class": "landing-text highlights-text"},
                ui.h2("📊 Key Highlights"),
                ui.div(
                    ui.p("• Comprehensive Threat Intelligence across regions and industries."),
                    ui.p("• Dynamic Malware Classification: Explore trojans, worms, rootkits, etc."),
                    ui.p("• Industry-Specific Vulnerabilities: Finance, healthcare, energy, and more."),
                    ui.p("• Global Threat Distribution Map with year-wise intensity."),
                    ui.p("• Supports Predictive Modeling & Machine Learning research."),
                    ui.p("• Interactive Visual Exploration via sliders and filters."),
                )
            ),
            ui.div(
                {"class": "landing-text who-text"},
                ui.h2("👤 Who Should Use This Dashboard?"),
                ui.div(
                    ui.p("• Cybersecurity professionals and SOC teams"),
                    ui.p("• Risk analysts and forensics experts"),
                    ui.p("• Data scientists and ML researchers"),
                    ui.p("• Policy makers and security consultants"),
                    ui.p("• Students and educators in cybersecurity"),
                )
            ),
            ui.div(
                {"class": "landing-text impact-text"},
                ui.h2("🚀 Purpose and Impact"),
                ui.p("This dashboard democratizes access to structured cybersecurity intelligence, enabling data-driven decisions and contributing to global digital resilience.")
            ),
            ui.div(
                {"class": "landing-image"},
                ui.tags.img(src="your_image_url_here", alt="Cybersecurity illustration")  # Replace with your image URL
            )
        )
    ),

    # Summary Tab
    ui.nav_panel("Summary",
        ui.input_numeric(
            "num_rows",
            "Number of Rows to Display:",
            min=1,
            max=len(data),
            value=50,
        ),
        ui.output_plot("loss_histogram")
    ),

    # By Country Tab
    ui.nav_panel("By Country",
        ui.output_plot("country_bar")
    ),

    # Title for the app
    title="Cyber Threat Dashboard"
)

# Define the server
def server(input, output, session):
    @render.plot
    def loss_histogram():
        num = input.num_rows()
        df_subset = data.head(num)
        fig, ax = plt.subplots()
        ax.hist(df_subset["financial_loss_millions"].dropna(), bins=10, edgecolor='black')
        ax.set_title(f"Financial Loss Distribution (Top {num} Records)")
        ax.set_xlabel("Financial Loss (in Millions)")
        ax.set_ylabel("Frequency")
        return fig

    @render.plot
    def country_bar():
        avg_loss = data.groupby("country")["financial_loss_millions"].mean().dropna().sort_values(ascending=False).head(10)
        fig, ax = plt.subplots()
        avg_loss.plot(kind="bar", ax=ax, color="skyblue", edgecolor="black")
        ax.set_title("Top 10 Countries by Avg. Financial Loss")
        ax.set_ylabel("Avg. Loss (Millions)")
        ax.set_xlabel("Country")
        return fig

# Run the app
app = App(app_ui, server)
