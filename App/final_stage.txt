from shiny import App, ui, render, reactive
import pandas as pd
import plotly.express as px
from shinywidgets import output_widget, render_widget

# Load the data
data = pd.read_csv("cyberthreat_clean.csv")
data['year'] = pd.to_datetime(data['year']).dt.year  # Convert to year only

# Custom CSS
custom_css = """
html, body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background-color: #121212;
    color: #ffffff;
    margin: 0;
    padding: 0;
    height: 100%;
    width: 100%;
}


.navbar {
    background-color: rgba(0, 0, 0, 0.8);
    z-index: 1000;
    position: fixed;
    top: 0;
    width: 100%;
    padding: 10px 0;
}

.navbar-nav {
    z-index: 1001;
}

.navbar-brand, .nav-link {
    color: white;
    padding: 10px;
}


.card {
    background-color: rgba(255, 255, 255, 0.1);
    border-radius: 8px;
    border: 1px solid rgba(255, 255, 255, 0.1);
    margin-top: 20px;
    position: relative;
    z-index: 10;
}
.card-header {
    background-color: rgba(0, 0, 0, 0.3);
    color: white;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    font-weight: bold;
    z-index: 11;
    padding: 10px;
}


.page-content {
    padding-top: 80px;
}


.landing-container {
    width: 100%;
    max-width: 1200px;
    margin: 120px auto 0 auto;
    padding: 20px;
    background-image: linear-gradient(rgba(0, 0, 0, 0.2), rgba(0, 0, 0, 0.2)));
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    background-color: rgba(0, 0, 0, 0.8);
    border-radius: 12px;
    position: relative;
    z-index: 1;
}
.home-section {
    margin: 30px 0;
}
.home-section h2 {
    color: #00FFFF;
    text-shadow: 0 0 5px #00ffff;
    margin-bottom: 20px;
    display: flex;
    align-items: center;
}
.home-section h2 i {
    margin-right: 10px;
    color: #00FFFF;
    text-shadow: 0 0 5px #00ffff;
    font-size: 24px;
}
.home-section h1 {
    display: flex;
    align-items: center;
    justify-content: center;
}
.home-section h1 i {
    margin-right: 10px;
    color: #00FFFF;
    text-shadow: 0 0 5px #00ffff;
    font-size: 32px;
}
.kpi-card {
    background: linear-gradient(135deg, #001f3d 0%, #003366 100%);
    border-radius: 12px;
    padding: 20px;
    text-align: center;
    box-shadow: 0 4px 15px rgba(0,0,0,0.3);
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    margin-bottom: 20px;
    border: 1px solid rgba(0, 255, 255, 0.2);
}
.kpi-value {
    font-size: 32px;
    font-weight: bold;
    color: #ffffff;
    text-shadow: 0 0 10px #00ffff, 0 0 20px #00ffff;
    letter-spacing: 1px;
    margin-bottom: 5px;
}
.kpi-subvalue {
    font-size: 20px;
    font-weight: bold;
    color: #00FFFF;
    margin-top: 8px;
    text-shadow: 0 0 5px #00ffff, 0 0 10px #00ffff;
    letter-spacing: 0.5px;
}
.kpi-label {
    font-size: 16px;
    color: rgba(255,255,255,0.8);
    margin-top: 8px;
}
.kpi-list {
    font-size: 16px;
    color: rgba(255,255,255,0.9);
    line-height: 1.6;
    text-align: left;
    margin-top: 10px;
}
.form-group label, .checkbox-group label, .form-check-label {
    color: white;
}
.data-table {
    width: 100%;
    border-collapse: collapse;
    margin: 1rem 0;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}
.data-table th {
    background-color: #333;
    color: #ffffff;
    padding: 12px;
    text-align: left;
    font-weight: bold;
    border-bottom: 2px solid #555;
    position: sticky;
    top: 0;
}
.data-table td {
    padding: 10px;
    border-bottom: 1px solid #444;
    color: #ffffff;
}
.data-table tr:hover td {
    background-color: #3a3a3a;
}
.home-section p {
    line-height: 1.6;
    color: rgba(255,255,255,0.9);
}
.home-section ul {
    list-style-type: disc;
    margin-left: 20px;
    color: rgba(255,255,255,0.9);
}
.home-section a {
    color: #1E90FF;
    text-decoration: none;
}
.home-section a:hover {
    text-decoration: underline;
}
"""

# UI (only showing the updated non-Home pages)
app_ui = ui.page_navbar(
    # Home page (unchanged, included for context)
    ui.nav_panel("Home",
        ui.tags.head(
            ui.tags.link(
                rel="stylesheet",
                href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css"
            )
        ),
        ui.tags.style(custom_css),
        ui.div(
            {"class": "landing-container"},
            ui.div(
                {"class": "home-section"},
                ui.h1(
                    ui.tags.i({"class": "fas fa-shield-alt"}),
                    "Welcome to the Global Cybersecurity Threat Analysis Dashboard 2015-2024",
                    style="color: white; text-align: center; font-size: 32px; margin-bottom: 30px;"
                ),
                ui.h2(ui.tags.i({"class": "fas fa-globe"}), "General Overview"),
                ui.p("This dashboard contains cyber threat intelligence data spanning 2015-2024, covering incidents across 10 countries with 3000 recorded cyber attacks. It provides comprehensive insights into attack patterns, financial impacts, affected users, and defense mechanisms, enabling stakeholders to make informed decisions about cybersecurity strategies."),
                ui.h2(ui.tags.i({"class": "fas fa-star"}), "Highlights of the Dashboard"),
                ui.tags.ul(
                    ui.tags.li("Interactive visualizations of cyber attack trends by year, country, and industry"),
                    ui.tags.li("Detailed analysis of resolution times and defense mechanism effectiveness"),
                    ui.tags.li("Regional threat distribution maps and industry-specific vulnerabilities"),
                    ui.tags.li("KPI cards showing critical metrics like total incidents, financial losses, and affected users"),
                    ui.tags.li("Comprehensive dataset exploration with filtering capabilities")
                ),
                ui.h2(ui.tags.i({"class": "fas fa-users"}), "Who Should Use This Dashboard"),
                ui.tags.ul(
                    ui.tags.li("Cybersecurity professionals analyzing global threat patterns"),
                    ui.tags.li("Policy makers developing national cybersecurity strategies"),
                    ui.tags.li("Industry leaders assessing sector-specific vulnerabilities"),
                    ui.tags.li("Researchers studying cyber attack trends and defense mechanisms"),
                    ui.tags.li("IT administrators planning organizational security measures")
                ),
                ui.h2(ui.tags.i({"class": "fas fa-chart-bar"}), "Dataset Overview"),
                ui.layout_columns(
                    ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("total_threats")), ui.div({"class": "kpi-label"}, "Unique Threat Types")),
                    ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("total_industries")), ui.div({"class": "kpi-label"}, "Industries Affected")),
                    ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("total_incidents")), ui.div({"class": "kpi-label"}, "Total Incidents Recorded")),
                    col_widths=[4, 4, 4]
                ),
                ui.layout_columns(
                    ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("avg_resolution")), ui.div({"class": "kpi-label"}, "Avg Resolution Time")),
                    ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("total_loss")), ui.div({"class": "kpi-label"}, "Total Financial Loss")),
                    ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, "Countries"), ui.div({"class": "kpi-list"}, ui.output_ui("countries_list")), ui.div({"class": "kpi-label"}, "Affected Countries")),
                    col_widths=[4, 4, 4]
                ),
                ui.layout_columns(
                    ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, "Threat Types"), ui.div({"class": "kpi-list"}, ui.output_ui("attack_types_list")), ui.div({"class": "kpi-label"}, "Types of Attacks")),
                    ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, "Industries"), ui.div({"class": "kpi-list"}, ui.output_ui("industries_list")), ui.div({"class": "kpi-label"}, "Affected Industries")),
                    col_widths=[6, 6]
                ),
                ui.h2(ui.tags.i({"class": "fas fa-database"}), "Dataset Source"),
                ui.p("The data is sourced from Kaggle: "),
                ui.tags.a("Global Cybersecurity Threats 2015-2024", href="https://www.kaggle.com/datasets/atharvasoundankar/global-cybersecurity-threats-2015-2024", target="_blank", style="color: #1E90FF;"),
                ui.h2(ui.tags.i({"class": "fas fa-compass"}), "Explore the Dashboard"),
                ui.tags.ul(
                    ui.tags.li(ui.tags.a("Yearly Trends", href="#", onclick="Shiny.setInputValue('_nav_', 'Yearly Trends')")),
                    ui.tags.li(ui.tags.a("Resolution Metrics", href="#", onclick="Shiny.setInputValue('_nav_', 'Resolution Metrics')")),
                    ui.tags.li(ui.tags.a("Regional Analysis", href="#", onclick="Shiny.setInputValue('_nav_', 'Regional Analysis')")),
                    ui.tags.li(ui.tags.a("Attack vs Defense", href="#", onclick="Shiny.setInputValue('_nav_', 'Attack vs Defense')")),
                    ui.tags.li(ui.tags.a("Threat Overview", href="#", onclick="Shiny.setInputValue('_nav_', 'Threat Overview')"))
                )
            )
        )
    ),
    # Yearly Trends 
    ui.nav_panel("Yearly Trends",
        ui.page_sidebar(
            ui.sidebar(
                ui.input_select("attack_type_filter", "Filter by Attack Type:", choices=["All"] + sorted(data["attack_type"].unique())),
                ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("highest_attacks_year")), ui.div({"class": "kpi-subvalue"}, ui.output_text_verbatim("total_attacks")), ui.div({"class": "kpi-label"}, "Peak Attack Year & Total Attacks")),
                ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("fastest_resolution_year")), ui.div({"class": "kpi-subvalue"}, ui.output_text_verbatim("yearly_avg_resolution")), ui.div({"class": "kpi-label"}, "Fastest Resolution Year & Avg Time")),
                ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("peak_loss_year")), ui.div({"class": "kpi-subvalue"}, ui.output_text_verbatim("total_financial_loss")), ui.div({"class": "kpi-label"}, "Worst Loss Year & Total Loss"))
            ),
            ui.div(
                {"class": "page-content"},
                ui.layout_columns(
                    ui.card(ui.card_header("Attacks Per Year"), output_widget("attacks_per_year"), style="height: 400px;"),
                    ui.card(ui.card_header("Resolution Time Trends"), output_widget("resolution_time_year"), style="height: 400px;"),
                    col_widths=[6, 6],
                    gap="20px"
                ),
                ui.card(ui.card_header("Financial Impact Over Time"), output_widget("financial_loss_year"), style="height: 400px; margin-top: 20px;")
            )
        )
    ),
    # Resolution Metrics 
    ui.nav_panel("Resolution Metrics",
        ui.page_sidebar(
            ui.sidebar(
                ui.input_select("resolution_year", "Select Year:", choices=["All"] + sorted(data["year"].unique().tolist())),
                ui.input_select("resolution_attack_type", "Attack Type:", choices=["All"] + sorted(data["attack_type"].unique())),
                ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("avg_resolution_time")), ui.div({"class": "kpi-subvalue"}, ui.output_text_verbatim("resolution_time_range")), ui.div({"class": "kpi-label"}, "Avg Resolution Time & Range")),
                ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("fastest_response_country")), ui.div({"class": "kpi-subvalue"}, ui.output_text_verbatim("slowest_response_country")), ui.div({"class": "kpi-label"}, "Fastest & Slowest Response Countries")),
                ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("top_defense_mechanism")), ui.div({"class": "kpi-subvalue"}, ui.output_text_verbatim("defense_mechanism_percentage")), ui.div({"class": "kpi-label"}, "Top Defense Mechanism & Usage %"))
            ),
            ui.div(
                {"class": "page-content"},
                ui.layout_columns(
                    ui.card(ui.card_header("Resolution Time by Country"), output_widget("resolution_boxplot"), style="height: 400px;"),
                    ui.card(ui.card_header("Defense Mechanism Distribution"), output_widget("defense_pie"), style="height: 400px;"),
                    col_widths=[6, 6],
                    gap="20px"
                ),
                ui.card(ui.card_header("Resolution Time by Defense Mechanism"), output_widget("defense_bar"), style="height: 400px; margin-top: 20px;")
            )
        )
    ),
    # Regional Analysis 
    ui.nav_panel("Regional Analysis",
        ui.page_sidebar(
            ui.sidebar(
                ui.input_select("region_attack_type", "Attack Type:", choices=["All"] + sorted(data["attack_type"].unique())),
                ui.input_select("region_year", "Select Year:", choices=["All"] + sorted(data["year"].unique().tolist())),
                ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("region_most_attacks")), ui.div({"class": "kpi-label"}, "Most Targeted Region")),
                ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("region_highest_loss")), ui.div({"class": "kpi-label"}, "Highest Financial Loss Region")),
                ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("region_fastest_response")), ui.div({"class": "kpi-label"}, "Fastest Response Region")),
                width=250
            ),
            ui.div(
                {"class": "page-content"},
                ui.layout_columns(
                    ui.card(ui.card_header("Regional Attack Distribution"), output_widget("region_attack_map"), style="height: 400px;"),
                    ui.card(ui.card_header("Top Industries by Region"), output_widget("region_industry_bar"), style="height: 400px;"),
                    col_widths=[6, 6],
                    gap="20px"
                ),
                ui.card(ui.card_header("Regional Metrics Comparison"), output_widget("region_metrics_bar"), style="height: 400px; margin-top: 20px;")
            )
        )
    ),
    # Attack vs Defense 
    ui.nav_panel("Attack vs Defense",
        ui.page_sidebar(
            ui.sidebar(
                ui.input_select("ad_attack_type", "Attack Type:", choices=["All"] + sorted(data["attack_type"].unique())),
                ui.input_select("ad_defense_type", "Defense Mechanism:", choices=["All"] + sorted(data["defense_mechanism"].unique())),
                ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("ad_effectiveness")), ui.div({"class": "kpi-label"}, "Avg Resolution Time (hours)")),
                ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("ad_attack_count")), ui.div({"class": "kpi-label"}, "Total Attacks")),
                ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("ad_success_rate")), ui.div({"class": "kpi-label"}, "Success Rate (Lower is Better)")),
                width=250
            ),
            ui.div(
                {"class": "page-content"},
                ui.layout_columns(
                    ui.card(ui.card_header("Attack-Defense Effectiveness"), output_widget("ad_heatmap"), style="height: 400px;"),
                    ui.card(ui.card_header("Defense Mechanism Performance"), output_widget("ad_boxplot"), style="height: 400px;"),
                    col_widths=[6, 6],
                    gap="20px"
                ),
                ui.card(ui.card_header("Attack Patterns by Defense"), output_widget("ad_sunburst"), style="height: 400px; margin-top: 20px;")
            )
        )
    ),
    # Threat Overview 
    ui.nav_panel("General Overview",
        ui.page_sidebar(
            ui.sidebar(
                ui.input_slider("year_range", "Select Year Range:", min=2015, max=2024, value=(2015, 2024)),
                ui.input_select("analysis_attack_type", "Attack Type:", choices=["All"] + sorted(data["attack_type"].unique())),
                ui.input_checkbox_group("analysis_countries", "Select Countries:", choices=sorted(data["country"].unique()), selected=sorted(data["country"].unique())[:5]),
                ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("kpi_total_incidents")), ui.div({"class": "kpi-subvalue"}, ui.output_text_verbatim("kpi_countries_affected")), ui.div({"class": "kpi-label"}, "Total Incidents & Countries Affected")),
                ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("kpi_avg_loss")), ui.div({"class": "kpi-subvalue"}, ui.output_text_verbatim("kpi_total_loss")), ui.div({"class": "kpi-label"}, "Avg & Total Financial Loss (M)")),
                ui.div({"class": "kpi-card"}, ui.div({"class": "kpi-value"}, ui.output_text_verbatim("kpi_avg_users")), ui.div({"class": "kpi-subvalue"}, ui.output_text_verbatim("kpi_total_users")), ui.div({"class": "kpi-label"}, "Avg & Total Affected Users")),
                width=300
            ),
            ui.div(
                {"class": "page-content"},
                ui.layout_columns(
                    ui.card(ui.card_header("Threat Analysis Scatter Plot"), output_widget("scatter_plotly"), style="height: 500px;"),
                    col_widths=[12]
                ),
                ui.layout_columns(
                    ui.card(ui.card_header("Top Vulnerabilities"), output_widget("vulnerability_pie"), style="height: 400px;"),
                    ui.card(ui.card_header("Regional Threat Distribution"), output_widget("threat_map"), style="height: 400px;"),
                    col_widths=[6, 6],
                    gap="20px"
                ),
                ui.card(ui.card_header("Detailed Data View"), ui.output_ui("detailed_table"), style="height: 400px; overflow: auto; margin-top: 20px;")
            )
        )
    ),
    title="Cyber Threat Analytics",
    bg="#121212",
    inverse=True,
    header=ui.tags.style(custom_css)
)
def server(input, output, session):
    # Home page KPI calculations
    @render.text
    def total_threats():
        return str(len(data["attack_type"].unique()))
    
    @render.text
    def total_industries():
        return str(len(data["industry"].unique()))
    
    @render.text
    def total_incidents():
        return f"{len(data):,}"
    
    @render.text
    def avg_resolution():
        avg_time = data['resolution_hours'].mean()
        return f"{avg_time:.1f} hours" if not pd.isna(avg_time) else "N/A"
    
    @render.text
    def total_loss():
        total_loss = data['financial_loss_millions'].sum()
        return f"${total_loss:,.2f}M" if not pd.isna(total_loss) else "N/A"
    
    @render.ui
    def countries_list():
        countries = sorted(data["country"].unique())
        return ui.tags.ul(
            *[ui.tags.li(country) for country in countries],
            style="list-style-type: disc; padding-left: 20px;"
        )
    
    @render.ui
    def attack_types_list():
        attack_types = sorted(data["attack_type"].unique())
        return ui.tags.ul(
            *[ui.tags.li(attack_type) for attack_type in attack_types],
            style="list-style-type: disc; padding-left: 20px;"
        )
    
    @render.ui
    def industries_list():
        industries = sorted(data["industry"].unique())
        return ui.tags.ul(
            *[ui.tags.li(industry) for industry in industries],
            style="list-style-type: disc; padding-left: 20px;"
        )
    
    # Year-wise Trends components
    @reactive.calc
    def year_trends_data():
        df = data.copy()
        if input.attack_type_filter() != "All":
            df = df[df["attack_type"] == input.attack_type_filter()]
        return df
    
    @render.text
    def highest_attacks_year():
        df = year_trends_data()
        year_counts = df['year'].value_counts()
        return str(year_counts.idxmax()) if not year_counts.empty else "N/A"
    
    @render.text
    def total_attacks():
        df = year_trends_data()
        return f"{len(df):,}"
    
    @render.text
    def fastest_resolution_year():
        df = year_trends_data()
        if df.empty:
            return "N/A"
        year_resolution = df.groupby('year')['resolution_hours'].mean()
        return str(year_resolution.idxmin()) if not year_resolution.empty else "N/A"
    
    @render.text
    def yearly_avg_resolution():
        df = year_trends_data()
        if df.empty:
            return "N/A"
        avg_time = df['resolution_hours'].mean()
        return f"{avg_time:.1f} hours" if not pd.isna(avg_time) else "N/A"
    
    @render.text
    def peak_loss_year():
        df = year_trends_data()
        if df.empty:
            return "N/A"
        year_loss = df.groupby('year')['financial_loss_millions'].sum()
        return str(year_loss.idxmax()) if not year_loss.empty else "N/A"
    
    @render.text
    def total_financial_loss():
        df = year_trends_data()
        if df.empty:
            return "N/A"
        total_loss = df['financial_loss_millions'].sum()
        return f"${total_loss:,.2f}M" if not pd.isna(total_loss) else "N/A"
    
    @render_widget
    def attacks_per_year():
        df = year_trends_data()
        if df.empty:
            return None
        year_counts = df['year'].value_counts().sort_index().reset_index()
        year_counts.columns = ['year', 'count']
        
        fig = px.line(
            year_counts,
            x='year',
            y='count',
            labels={'count': 'Number of Attacks', 'year': 'Year'},
            markers=True
        )
        
        fig.update_layout(
            plot_bgcolor='#1e1e1e',
            paper_bgcolor='#121212',
            font=dict(color='white'),
            xaxis=dict(title='Year', showgrid=True, gridcolor='#333'),
            yaxis=dict(title='Number of Attacks', showgrid=True, gridcolor='#333'),
            margin=dict(l=60, r=30, t=30, b=60)
        )
        
        fig.update_traces(
            line=dict(width=3, color='#1E90FF'),
            marker=dict(size=8, color='#FF6347')
        )
        
        return fig
    
    @render_widget
    def resolution_time_year():
        df = year_trends_data()
        if df.empty:
            return None
        year_resolution = df.groupby('year')['resolution_hours'].mean().reset_index()
        
        fig = px.line(
            year_resolution,
            x='year',
            y='resolution_hours',
            labels={'resolution_hours': 'Average Resolution Time (hours)', 'year': 'Year'},
            markers=True
        )
        
        fig.update_layout(
            plot_bgcolor='#1e1e1e',
            paper_bgcolor='#121212',
            font=dict(color='white'),
            xaxis=dict(title='Year', showgrid=True, gridcolor='#333'),
            yaxis=dict(title='Resolution Time (hours)', showgrid=True, gridcolor='#333'),
            margin=dict(l=60, r=30, t=30, b=60)
        )
        
        fig.update_traces(
            line=dict(width=3, color='#32CD32'),
            marker=dict(size=8, color='#FF6347')
        )
        
        return fig
    
    @render_widget
    def financial_loss_year():
        df = year_trends_data()
        if df.empty:
            return None
        year_loss = df.groupby('year')['financial_loss_millions'].sum().reset_index()
        
        fig = px.area(
            year_loss,
            x='year',
            y='financial_loss_millions',
            labels={'financial_loss_millions': 'Total Financial Loss (Millions)', 'year': 'Year'}
        )
        
        fig.update_layout(
            plot_bgcolor='#1e1e1e',
            paper_bgcolor='#121212',
            font=dict(color='white'),
            xaxis=dict(title='Year', showgrid=True, gridcolor='#333'),
            yaxis=dict(title='Financial Loss (Millions USD)', showgrid=True, gridcolor='#333'),
            margin=dict(l=60, r=30, t=30, b=60)
        )
        
        fig.update_traces(
            line=dict(width=3, color='#FF6347'),
            fillcolor='rgba(255, 99, 71, 0.4)'
        )
        
        return fig

    # Resolution Metrics components
    @reactive.calc
    def resolution_data():
        df = data.copy()
        if input.resolution_year() != "All":
            df = df[df["year"] == int(input.resolution_year())]
        if input.resolution_attack_type() != "All":
            df = df[df["attack_type"] == input.resolution_attack_type()]
        return df
    
    @render.text
    def avg_resolution_time():
        df = resolution_data()
        if df.empty:
            return "N/A"
        avg_time = df['resolution_hours'].mean()
        return f"{avg_time:.1f} hours" if not pd.isna(avg_time) else "N/A"
    
    @render.text
    def resolution_time_range():
        df = resolution_data()
        if df.empty:
            return "N/A"
        min_time = df['resolution_hours'].min()
        max_time = df['resolution_hours'].max()
        return f"{min_time:.1f}h - {max_time:.1f}h"
    
    @render.text
    def fastest_response_country():
        df = resolution_data()
        if df.empty:
            return "N/A"
        country_res = df.groupby('country')['resolution_hours'].mean().sort_values()
        return str(country_res.idxmin()) if not country_res.empty else "N/A"
    
    @render.text
    def slowest_response_country():
        df = resolution_data()
        if df.empty:
            return "N/A"
        country_res = df.groupby('country')['resolution_hours'].mean().sort_values()
        return str(country_res.idxmax()) if not country_res.empty else "N/A"
    
    @render.text
    def top_defense_mechanism():
        df = resolution_data()
        if df.empty:
            return "N/A"
        defense_counts = df['defense_mechanism'].value_counts()
        return str(defense_counts.idxmax()) if not defense_counts.empty else "N/A"
    
    @render.text
    def defense_mechanism_percentage():
        df = resolution_data()
        if df.empty:
            return "N/A"
        top_mechanism = df['defense_mechanism'].value_counts().idxmax()
        percentage = (df['defense_mechanism'].value_counts(normalize=True).max() * 100)
        return f"{percentage:.1f}% {top_mechanism}"
    
    @render_widget
    def resolution_boxplot():
        df = resolution_data()
        if df.empty:
            return None
        
        fig = px.box(
            df,
            x='country',
            y='resolution_hours',
            labels={'resolution_hours': 'Resolution Time (hours)', 'country': 'Country'},
            color='country'
        )
        
        fig.update_layout(
            plot_bgcolor='#1e1e1e',
            paper_bgcolor='#121212',
            font=dict(color='white'),
            xaxis=dict(title='Country', showgrid=True, gridcolor='#333'),
            yaxis=dict(title='Resolution Time (hours)', showgrid=True, gridcolor='#333'),
            margin=dict(l=60, r=30, t=30, b=60),
            showlegend=False
        )
        
        return fig
    
    @render_widget
    def defense_pie():
        df = resolution_data()
        if df.empty:
            return None
        
        defense_counts = df['defense_mechanism'].value_counts().reset_index()
        defense_counts.columns = ['defense_mechanism', 'count']
        
        fig = px.pie(
            defense_counts,
            names='defense_mechanism',
            values='count',
            hole=0.3,
            labels={'count': 'Usage Count'},
            color_discrete_sequence=px.colors.sequential.Plasma
        )
        
        fig.update_layout(
            plot_bgcolor='#1e1e1e',
            paper_bgcolor='#121212',
            font=dict(color='white'),
            margin=dict(l=20, r=20, t=40, b=20),
            legend=dict(font=dict(color='white'))
        )
        
        fig.update_traces(
            textposition='inside',
            textfont_color='white'
        )
        
        return fig
    
    @render_widget
    def defense_bar():
        df = resolution_data()
        if df.empty:
            return None
        
        defense_avg = df.groupby('defense_mechanism')['resolution_hours'].mean().sort_values().reset_index()
        
        fig = px.bar(
            defense_avg,
            x='resolution_hours',
            y='defense_mechanism',
            labels={'resolution_hours': 'Avg Resolution Time (hours)', 'defense_mechanism': 'Defense Mechanism'},
            orientation='h',
            color='defense_mechanism'
        )
        
        fig.update_layout(
            plot_bgcolor='#1e1e1e',
            paper_bgcolor='#121212',
            font=dict(color='white'),
            xaxis=dict(title='Avg Resolution Time (hours)', showgrid=True, gridcolor='#333'),
            yaxis=dict(title='Defense Mechanism', showgrid=True, gridcolor='#333'),
            margin=dict(l=60, r=30, t=30, b=60),
            showlegend=False
        )
        
        return fig

    # Regional Analysis components
    @reactive.calc
    def region_data():
        df = data.copy()
        if input.region_attack_type() != "All":
            df = df[df["attack_type"] == input.region_attack_type()]
        if input.region_year() != "All":
            df = df[df["year"] == int(input.region_year())]
        return df
    
    @render.text
    def region_most_attacks():
        df = region_data()
        if df.empty:
            return "N/A"
        region_counts = df['country'].value_counts()
        return str(region_counts.idxmax()) if not region_counts.empty else "N/A"
    
    @render.text
    def region_highest_loss():
        df = region_data()
        if df.empty:
            return "N/A"
        region_loss = df.groupby('country')['financial_loss_millions'].sum()
        return str(region_loss.idxmax()) if not region_loss.empty else "N/A"
    
    @render.text
    def region_fastest_response():
        df = region_data()
        if df.empty:
            return "N/A"
        region_response = df.groupby('country')['resolution_hours'].mean()
        return str(region_response.idxmin()) if not region_response.empty else "N/A"
    
    @render_widget
    def region_attack_map():
        df = region_data()
        if df.empty:
            return None
            
        region_counts = df.groupby('country').size().reset_index(name='attack_count')
        
        fig = px.choropleth(
            region_counts,
            locations="country",
            locationmode="country names",
            color="attack_count",
            hover_name="country",
            hover_data={"attack_count": True, "country": False},
            projection="natural earth",
            color_continuous_scale=px.colors.sequential.Plasma,
            labels={'attack_count': 'Number of Attacks'}
        )
        
        fig.update_layout(
            plot_bgcolor='#1e1e1e',
            paper_bgcolor='#121212',
            font=dict(color='white'),
            geo=dict(
                showframe=False,
                showcoastlines=True,
                projection_type='equirectangular',
                landcolor='rgb(217, 217, 217)',
                bgcolor='rgba(0,0,0,0)'
            ),
            margin=dict(l=20, r=20, t=40, b=20),
            coloraxis_colorbar=dict(
                title='Attack Count',
                tickfont=dict(color='white'),
                title_font=dict(color='white')
            )
        )
        
        return fig
    
    @render_widget
    def region_industry_bar():
        df = region_data()
        if df.empty:
            return None
            
        industry_counts = df.groupby(['country', 'industry']).size().reset_index(name='count')
        top_industries = industry_counts.groupby('country').apply(lambda x: x.nlargest(3, 'count')).reset_index(drop=True)
        
        fig = px.bar(
            top_industries,
            x='country',
            y='count',
            color='industry',
            labels={'count': 'Number of Attacks', 'country': 'Country', 'industry': 'Industry'},
            barmode='group'
        )
        
        fig.update_layout(
            plot_bgcolor='#1e1e1e',
            paper_bgcolor='#121212',
            font=dict(color='white'),
            xaxis=dict(title='Country', showgrid=True, gridcolor='#333'),
            yaxis=dict(title='Number of Attacks', showgrid=True, gridcolor='#333'),
            margin=dict(l=60, r=30, t=30, b=60),
            legend=dict(font=dict(color='white'))
        )
        
        return fig
    
    @render_widget
    def region_metrics_bar():
        df = region_data()
        if df.empty:
            return None
            
        region_stats = df.groupby('country').agg({
            'financial_loss_millions': 'sum',
            'affected_users': 'sum',
            'resolution_hours': 'mean',
            'attack_type': 'count'
        }).reset_index()
        region_stats.rename(columns={'attack_type': 'attack_count'}, inplace=True)
        
        melted_stats = region_stats.melt(
            id_vars=['country'],
            value_vars=['financial_loss_millions', 'affected_users', 'resolution_hours', 'attack_count'],
            var_name='metric',
            value_name='value'
        )
        
        metric_labels = {
            'financial_loss_millions': 'Financial Loss (M)',
            'affected_users': 'Affected Users',
            'resolution_hours': 'Avg Resolution (hrs)',
            'attack_count': 'Attack Count'
        }
        melted_stats['metric'] = melted_stats['metric'].map(metric_labels)
        
        fig = px.bar(
            melted_stats,
            x='country',
            y='value',
            color='metric',
            barmode='group',
            labels={'value': 'Value', 'country': 'Country', 'metric': 'Metric'}
        )
        
        fig.update_layout(
            plot_bgcolor='#1e1e1e',
            paper_bgcolor='#121212',
            font=dict(color='white'),
            xaxis=dict(title='Country', showgrid=True, gridcolor='#333'),
            yaxis=dict(title='Value', showgrid=True, gridcolor='#333'),
            margin=dict(l=60, r=30, t=60, b=60),
            legend=dict(font=dict(color='white'))
        )
        
        return fig

    # Attack-Defense Analysis components
    @reactive.calc
    def ad_data():
        df = data.copy()
        if input.ad_attack_type() != "All":
            df = df[df["attack_type"] == input.ad_attack_type()]
        if input.ad_defense_type() != "All":
            df = df[df["defense_mechanism"] == input.ad_defense_type()]
        return df
    
    @render.text
    def ad_effectiveness():
        df = ad_data()
        if df.empty:
            return "N/A"
        avg_resolution = df['resolution_hours'].mean()
        return f"{avg_resolution:.1f} hours" if not pd.isna(avg_resolution) else "N/A"
    
    @render.text
    def ad_attack_count():
        df = ad_data()
        return f"{len(df):,}"
    
    @render.text
    def ad_success_rate():
        df = ad_data()
        if df.empty:
            return "N/A"
        avg_resolution = df['resolution_hours'].mean()
        max_resolution = data['resolution_hours'].max()
        success_rate = 100 * (1 - (avg_resolution / max_resolution))
        return f"{success_rate:.1f}%" if not pd.isna(success_rate) else "N/A"
    
    @render_widget
    def ad_heatmap():
        df = data.copy()
        if df.empty:
            return None
            
        heatmap_data = df.groupby(['attack_type', 'defense_mechanism'])['resolution_hours'].mean().unstack()
        
        fig = px.imshow(
            heatmap_data,
            labels=dict(x="Defense Mechanism", y="Attack Type", color="Avg Resolution (hours)"),
            color_continuous_scale=px.colors.sequential.Plasma,
            aspect="auto"
        )
        
        fig.update_layout(
            plot_bgcolor='#1e1e1e',
            paper_bgcolor='#121212',
            font=dict(color='white'),
            xaxis=dict(title='Defense Mechanism', showgrid=False),
            yaxis=dict(title='Attack Type', showgrid=False),
            margin=dict(l=80, r=30, t=50, b=80),
            coloraxis_colorbar=dict(
                title='Avg Resolution (hours)',
                tickfont=dict(color='white'),
                title_font=dict(color='white')
            )
        )
        
        return fig
    
    @render_widget
    def ad_boxplot():
        df = ad_data()
        if df.empty:
            return None
            
        fig = px.box(
            df,
            x='defense_mechanism',
            y='resolution_hours',
            color='attack_type',
            labels={'resolution_hours': 'Resolution Time (hours)', 'defense_mechanism': 'Defense Mechanism', 'attack_type': 'Attack Type'},
            notched=True
        )
        
        fig.update_layout(
            plot_bgcolor='#1e1e1e',
            paper_bgcolor='#121212',
            font=dict(color='white'),
            xaxis=dict(title='Defense Mechanism', showgrid=True, gridcolor='#333'),
            yaxis=dict(title='Resolution Time (hours)', showgrid=True, gridcolor='#333'),
            margin=dict(l=60, r=30, t=30, b=60),
            legend=dict(font=dict(color='white'))
        )
        
        return fig
    
    @render_widget
    def ad_sunburst():
        df = ad_data()
        if df.empty:
            return None
            
        fig = px.sunburst(
            df,
            path=['attack_type', 'defense_mechanism', 'vulnerability_type'],
            values='financial_loss_millions',
            color='resolution_hours',
            color_continuous_scale=px.colors.sequential.Plasma,
            labels={'financial_loss_millions': 'Financial Loss', 'resolution_hours': 'Resolution Time'}
        )
        
        fig.update_layout(
            plot_bgcolor='#1e1e1e',
            paper_bgcolor='#121212',
            font=dict(color='white'),
            margin=dict(l=20, r=20, t=40, b=20)
        )
        
        return fig

    # Interactive Analysis components
    @reactive.calc
    def filtered_data():
        start, end = input.year_range()
        df = data[data["year"].between(start, end)]
        
        if input.analysis_attack_type() != "All":
            df = df[df["attack_type"] == input.analysis_attack_type()]
            
        if input.analysis_countries():
            df = df[df["country"].isin(input.analysis_countries())]
            
        return df

    @render.text
    def kpi_total_incidents():
        df = filtered_data()
        return f"{len(df):,}"

    @render.text
    def kpi_countries_affected():
        df = filtered_data()
        return f"{len(df['country'].unique())} countries"

    @render.text
    def kpi_avg_loss():
        df = filtered_data()
        avg_loss = df['financial_loss_millions'].mean()
        return f"${avg_loss:,.2f}M" if not pd.isna(avg_loss) else "$0.00M"

    @render.text
    def kpi_total_loss():
        df = filtered_data()
        total_loss = df['financial_loss_millions'].sum()
        return f"${total_loss:,.2f}M" if not pd.isna(total_loss) else "$0.00M"

    @render.text
    def kpi_avg_users():
        df = filtered_data()
        avg_users = df['affected_users'].mean()
        return f"{avg_users:,.0f}" if not pd.isna(avg_users) else "0"

    @render.text
    def kpi_total_users():
        df = filtered_data()
        total_users = df['affected_users'].sum()
        return f"{total_users:,}" if not pd.isna(total_users) else "0"

    @render_widget
    def scatter_plotly():
        df = filtered_data()
        if df.empty:
            return None
        
        fig = px.scatter(
            df,
            x="financial_loss_millions",
            y="affected_users",
            color="attack_type",
            size="resolution_hours",
            hover_data=["country", "industry", "vulnerability_type", "year"],
            labels={
                "financial_loss_millions": "Financial Loss (Millions)",
                "affected_users": "Affected Users",
                "attack_type": "Attack Type"
            },
            color_discrete_sequence=px.colors.qualitative.Vivid
        )
        
        fig.update_layout(
            plot_bgcolor='rgba(40,40,40,0.5)',
            paper_bgcolor='rgba(0,0,0,0)',
            height=450,
            font=dict(color='white'),
            legend=dict(
                orientation="h",
                yanchor="bottom",
                y=-0.3,
                xanchor="center",
                x=0.5,
                font=dict(color='white')
            ),
            margin=dict(l=60, r=20, t=40, b=120),
            xaxis=dict(
                title=dict(text="Financial Loss (Millions)", standoff=20, font=dict(color='white')),
                tickangle=-30,
                tickfont=dict(size=10, color='white'),
                showgrid=True,
                gridcolor='rgba(255,255,255,0.1)'
            ),
            yaxis=dict(
                title=dict(text="Affected Users", standoff=20, font=dict(color='white')),
                tickfont=dict(size=10, color='white'),
                showgrid=True,
                gridcolor='rgba(255,255,255,0.1)'
            )
        )
        return fig

    @render_widget
    def vulnerability_pie():
        df = filtered_data()
        if df.empty:
            return None
        vuln_counts = df['vulnerability_type'].value_counts().nlargest(5).reset_index()
        fig = px.pie(
            vuln_counts,
            names='vulnerability_type',
            values='count',
            hole=0.3,
            labels={'count': 'Number of Incidents'},
            color_discrete_sequence=px.colors.sequential.Plasma
        )
        fig.update_layout(
            height=300,
            margin=dict(l=20, r=20, t=40, b=100),
            showlegend=True,
            font=dict(size=10, color='white'),
            paper_bgcolor='rgba(0,0,0,0)',
            plot_bgcolor='rgba(0,0,0,0)',
            legend=dict(
                orientation="h",
                yanchor="bottom",
                y=-0.5,
                xanchor="center",
                x=0.5,
                font=dict(color='white')
            )
        )
        fig.update_traces(
            textposition='inside',
            textfont_size=10,
            textinfo='percent',
            textfont_color='white'
        )
        return fig

    @render_widget
    def threat_map():
        df = filtered_data()
        if df.empty:
            return None
            
        country_data = df.groupby('country').agg({
            'financial_loss_millions': 'sum',
            'affected_users': 'sum',
            'attack_type': 'count'
        }).reset_index()
        country_data.rename(columns={'attack_type': 'incident_count'}, inplace=True)
        
        fig = px.choropleth(
            country_data,
            locations="country",
            locationmode="country names",
            color="financial_loss_millions",
            hover_name="country",
            hover_data={
                "financial_loss_millions": ":,.2f",
                "affected_users": ":,",
                "incident_count": True,
                "country": False
            },
            projection="natural earth",
            color_continuous_scale=px.colors.sequential.Plasma,
            labels={'financial_loss_millions': 'Financial Loss (Millions)'},
            range_color=[0, country_data['financial_loss_millions'].quantile(0.95)]
        )
        
        fig.update_layout(
            height=400,
            margin=dict(l=20, r=20, t=40, b=20),
            geo=dict(
                showframe=False,
                showcoastlines=True,
                projection_type='equirectangular',
                landcolor='rgb(217, 217, 217)',
                bgcolor='rgba(0,0,0,0)'
            ),
            paper_bgcolor='rgba(0,0,0,0)',
            plot_bgcolor='rgba(0,0,0,0)',
            font=dict(color='white'),
            coloraxis_colorbar=dict(
                title='Financial Loss (Millions)',
                tickfont=dict(color='white'),
                title_font=dict(color='white')
            )
        )
        
        return fig

    @render.ui
    def detailed_table():
        df = filtered_data()
        if df.empty:
            return ui.div("No data available", style="color: white; padding: 20px;")
        
        display_df = df[[
            'country', 'year', 'attack_type', 'industry', 
            'financial_loss_millions', 'affected_users', 
            'resolution_hours', 'defense_mechanism'
        ]].sort_values('financial_loss_millions', ascending=False).head(100)
        
        headers = [
            ui.tags.th(col.replace('_', ' ').title(), 
                      style="padding: 12px; text-align: left;")
            for col in display_df.columns
        ]
        
        rows = []
        for _, row in display_df.iterrows():
            cells = [
                ui.tags.td(str(row[col]), 
                          style="padding: 10px; border-bottom: 1px solid #444;")
                for col in display_df.columns
            ]
            rows.append(ui.tags.tr(*cells))
        
        return ui.tags.div(
            ui.tags.table(
                ui.tags.thead(ui.tags.tr(*headers)),
                ui.tags.tbody(*rows),
                style="""
                    width: 100%;
                    border-collapse: collapse;
                    color: white;
                """
            ),
            style="overflow: auto; height: 100%;"
        )

app = App(app_ui, server)