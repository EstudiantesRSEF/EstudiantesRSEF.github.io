---
layout: page
title: Delegaciones
description: Descubre qué son las Delegaciones del Grupo de Estudiantes de la RSEF, dónde están y cómo crear una nueva en tu universidad o centro.
permalink: /delegaciones/
redirect_from:
---

En esta página podrás encontrar información sobre qué son, dónde están y cómo crear una nueva Delegación del Grupo de Estudiantes de la RSEF. 

## ¿Qué son?

Descubre con este vídeo todo lo que nuestras Delegaciones pueden ofrecerte:

<div class="delegation-video">
    <iframe src="https://www.youtube.com/embed/hm7Ur7Jxh_0?rel=0" title="Vídeo sobre las Delegaciones" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

## ¿Dónde están?

{% assign n = 0 %}
{% for item in site.data.LC %}
    {% unless item.congelado %}
        {% assign n = n | plus: 1 %}
    {% endunless %}
{% endfor %}

El Grupo de Estudiantes de la RSEF cuenta por el momento con {{ n }} Delegaciones en:

<ul id="presidenti_LC" class="collection delegations-grid">
    {% for item in site.data.LC %}
        {% unless item.congelado %}
                <li class="collection-item avatar waves-effect waves-light delegation-card" id="{{ item.nombre }}">
                    <a href="#{{item.id}}" class="modal-trigger delegation-photo" aria-label="Ver información de la Delegación de {{ item.nombre }}">
                        {% assign image = "/img/presidenti/vuoto.png" %}
                        {% unless item.img == "" %}
                            {% assign image = item.img %}
                        {% endunless %}
                        <img src="{{ image }}" alt="Delegación de {{ item.nombre }}" {% if item.id == "MadridUAM" %}data-uam-photo{% endif %}>
                    </a>
                    <div class="delegation-logo tertiary-content">
                        <img src="{{ item.logo }}">
                    </div>
                    <div class="delegation-content">
                    <a href="#{{item.id}}" class="modal-trigger delegation-name" style="color: rgba(0, 0, 0, 0.87)">
                        Delegación de <b>{{ item.nombre }}</b>
                    </a>
                    <p class="delegation-details">
                        {% if item.presidente != nil %}
                        Presidenta/e: {{ item.presidente }}
                        {% endif %}
                        <br>
                        Fundación: {{ item.fundacion }}
                        <br>
                        {% if item.ex != nil %}
                            Ex presidentes/as: 
                                {% for ex in item.ex limit:3 %}
                                    {{ ex.nombre_ex }}
                                {% if forloop.last == false %}, {% endif %}
                               {% endfor %}
                        {% endif %}         
                    </p>
                    <div class="delegation-links">
                    {% if item.ins != nil %}    
                    <a href="{{ item.ins }}" target="_blank" title="Página Instagram">
                        <i class="fa fa-lg fa-instagram" aria-hidden="true"></i>
                    </a>
                    {% endif %}
                    {% if item.tw != nil %} 
                        <a href="{{ item.tw }}" target="_blank" title="Página Twitter">
                            <i class="fa fa-lg fa-twitter-square" aria-hidden="true"></i>
                        </a>
                    {% endif %}
                    {% if item.fb != nil %} 
                        <a href="{{ item.fb }}" target="_blank" title="Página Facebook">
                            <i class="fa fa-lg fa-facebook-square" aria-hidden="true"></i>
                        </a>
                    {% endif %}
                    {% if item.url != nil %}    
                        <a href="{{ item.url }}" target="_blank" title="Página Web">
                            <i class="fa fa-lg fa-globe" aria-hidden="true"></i>
                        </a>
                    {% endif %}
                    {% if item.reglamento != nil %}
                        <a href="{{ item.reglamento }}" target="_blank" title="Reglamento Interno">
                            <i class="fa fa-lg fa-file-text"></i>
                        </a>
                    {% endif %}
                    <a href="mailto:{{ item.mail }};" title="Email Delegación">
                        <i class="fa fa-lg fa-envelope"></i>
                    </a>
                    </div>
                    </div>
                </li>
        {% endunless %}
    {% endfor %}
</ul>


## ¿Quieres crear una nueva Delegación?

Consulta [esta página](/nueva-delegacion/) para informarte del proceso. Para cualquier duda, no dudes en escribir a nuestros vocales:
<div style="display: flex; gap: 20px;">
  <figure style="margin: 0; text-align: center; width: 100px;">
    <img src="/img/junta25-27/Parra.png" style="width: 100px; height: 100px; border-radius: 50%; object-fit: cover; display: block;">
    <figcaption style="margin-top: 8px; font-size: 14px;"><a href="mailto:javierdlparra02@gmail.com">Javier de la Parra</a></figcaption>
  </figure>

  <figure style="margin: 0; text-align: center; width: 100px;">
    <img src="/img/junta25-27/Javi.png" style="width: 100px; height: 100px; border-radius: 50%; object-fit: cover; display: block;">
    <figcaption style="margin-top: 8px; font-size: 14px;"><a href="mailto:javierrodriguezjimenez1@gmail.com">Javier Rodríguez</a></figcaption>
  </figure>
</div>


<!-- Modales -->

{% for item in site.data.LC %}
{% unless item.congelado %}

<div id="{{item.id}}" class="modal delegation-modal">
  <div class="modal-content">
    <div class="section delegation-modal-section">
      <div class="row">
        <div class="col s12 m6 l6">
          <div class="row center delegation-modal-photo">
        <img src="{{ item.img }}" alt="Delegación de {{ item.nombre }}" {% if item.id == "MadridUAM" %}data-uam-photo{% endif %}>
          </div>
        </div>
        <div class="col s12 m6 l6">        
          <div class="row center delegation-modal-details">
            <h1 class="justify">{{ item.nombre }}</h1>
                 <h5 class="justify"> Desde {{ item.fundacion }}</h5>
        <h5>Equipo</h5>
        <ul style="text-align: left;">
            <li><b>Presidencia:</b> {{item.presidente}}</li>
            <li><b>Vicepresidencia:</b> {{item.vicepresidente}}</li>
            <li><b>Secretaría:</b> {{item.secretario}}</li>
            <li><b>Tesorería:</b> {{item.tesorero}} </li>
            {% if item.colaboradores != nil %}  
                <li><b>Colaboradores</b>:
                    <ul>
                    {% for col in item.colaboradores %}
                        <li> {{col.nombre_col}} </li>
                    {% endfor %}    
                    </ul>               
                </li>           
            {% endif %}   
            {% if item.ex != nil %} 
                <li><b>Expresidentes</b>:
                    <ul>
                    {% for ex in item.ex %}
                        <li> {{ex.nombre_ex}} </li>
                    {% endfor %}    
                    </ul>               
                </li>           
            {% endif %}   
        </ul>   
        
        <!-- Iconos de contacto en el modal -->
        <div class="row center" style="margin-top: 20px;">
            {% if item.url != nil %}    
                <a href="{{ item.url }}" target="_blank" title="Página Web" style="margin-right: 15px; color: inherit;">
                    <i class="fa fa-2x fa-globe" aria-hidden="true"></i>
                </a>
            {% endif %}
            
            <a href="mailto:{{ item.mail }}" title="Email Delegación" style="color: inherit;">
                <i class="fa fa-2x fa-envelope"></i>
            </a>
        </div>
        
          </div>
        </div>
      </div>      
    </div>
   </div>  
   <div class="modal-footer">
     <a href="#!" class="modal-close waves-effect waves-green btn-flat">CERRAR</a>
   </div>
 </div>
{% endunless %}
{% endfor %}

<style>
    .delegation-video {
        position: relative;
        width: min(100%, 700px);
        aspect-ratio: 16 / 9;
        margin: 0 auto 24px;
    }

    .delegation-video iframe {
        position: absolute;
        inset: 0;
        width: 100%;
        height: 100%;
        border: 0;
    }

    #presidenti_LC.delegations-grid {
        display: grid;
        grid-template-columns: 1fr;
        gap: 18px;
        margin: 24px 0;
        border: 0;
        overflow: visible;
        background: transparent;
    }

    #presidenti_LC .delegation-card {
        position: relative;
        display: grid;
        grid-template-columns: 260px minmax(0, 1fr);
        height: 200px;
        min-height: 200px;
        margin: 0;
        padding: 0;
        overflow: hidden;
        border: 1px solid #e5e7eb;
        border-radius: 14px;
        background: #fff;
        box-shadow: 0 8px 24px rgba(27, 39, 51, 0.08);
        transition: transform 180ms ease, box-shadow 180ms ease, border-color 180ms ease;
    }

    #presidenti_LC .delegation-name::after {
        position: absolute;
        inset: 0;
        content: "";
    }

    #presidenti_LC .delegation-card:hover {
        transform: translateY(-3px);
        border-color: rgba(86, 55, 118, 0.28);
        box-shadow: 0 14px 32px rgba(27, 39, 51, 0.14);
    }

    #presidenti_LC .delegation-photo {
        position: relative;
        z-index: 1;
        display: block;
        width: 260px;
        height: 200px;
        overflow: hidden;
        background: #f1f3f5;
    }

    #presidenti_LC .delegation-photo img,
    #presidenti_LC .delegation-photo img.circle {
        position: static;
        display: block;
        width: 100%;
        height: 200px;
        object-fit: cover;
        object-position: center;
        border-radius: 0;
    }

    #presidenti_LC .delegation-content {
        min-width: 0;
        padding: 18px 100px 16px 20px;
    }

    #presidenti_LC .delegation-name {
        display: block;
        margin-bottom: 8px;
        font-size: 1.08rem;
        line-height: 1.35;
    }

    #presidenti_LC .delegation-details {
        margin: 0;
        color: #4b5563;
        line-height: 1.55;
        font-size: 0.92rem;
    }

    #presidenti_LC .delegation-logo {
        position: absolute;
        top: 16px;
        right: 16px;
        width: 84px;
        height: 84px;
        float: none;
        max-width: none;
    }

    #presidenti_LC .delegation-logo img {
        display: block;
        width: 84px;
        height: 84px;
        max-width: 84px;
        max-height: 84px;
        object-fit: contain;
    }

    #presidenti_LC .delegation-links {
        display: flex;
        align-items: center;
        gap: 10px;
        margin-top: 12px;
    }

    #presidenti_LC .delegation-links a {
        position: relative;
        z-index: 1;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        width: 30px;
        height: 30px;
        border-radius: 50%;
        background: #f3f1f6;
        transition: background 160ms ease, transform 160ms ease;
    }

    #presidenti_LC .delegation-links a:hover {
        background: #ebe5f2;
        transform: translateY(-1px);
    }

    @media (max-width: 800px) {
        #presidenti_LC.delegations-grid {
            grid-template-columns: 1fr;
        }
    }

    @media (max-width: 520px) {
        #presidenti_LC .delegation-card {
            grid-template-columns: 112px minmax(0, 1fr);
            height: 168px;
            min-height: 168px;
        }

        #presidenti_LC .delegation-photo,
        #presidenti_LC .delegation-photo img,
        #presidenti_LC .delegation-photo img.circle {
            width: 112px;
            height: 168px;
            min-height: 168px;
        }

        #presidenti_LC .delegation-content {
            padding: 14px 14px 12px 16px;
        }

        #presidenti_LC .delegation-logo {
            display: none;
        }
    }

    .delegation-modal-photo {
        height: 360px;
        margin: 0;
        overflow: hidden;
        border-radius: 14px;
        background: #f1f3f5;
    }

    .delegation-modal-photo img {
        display: block;
        width: 100%;
        height: 100%;
        object-fit: cover;
        object-position: center;
    }

    .delegation-modal-section {
        padding-left: 0;
        padding-right: 0;
    }

    .delegation-modal-details {
        padding-top: 24px;
    }

    @media (max-width: 600px) {
        .delegation-modal {
            width: calc(100% - 24px) !important;
            max-height: calc(100vh - 24px);
        }

        .delegation-modal .modal-content {
            padding: 16px;
        }

        .delegation-modal .row > .col {
            flex: 0 0 100%;
            width: 100%;
        }

        .delegation-modal-photo {
            height: clamp(180px, 55vw, 280px);
        }

        .delegation-modal-details {
            padding-top: 8px;
        }
    }

    .uam-clown {
        width: min(22rem, calc(100% - 2rem));
        border: 0;
        border-radius: 8px;
        padding: 2rem;
        text-align: center;
        box-shadow: 0 12px 40px rgba(0, 0, 0, 0.35);
    }

    .uam-clown::backdrop {
        background: rgba(0, 0, 0, 0.72);
    }

    .uam-clown__face {
        display: block;
        font-size: 8rem;
        line-height: 1.2;
    }
</style>

<dialog id="uam-clown" class="uam-clown" aria-labelledby="uam-clown-title">
    <span class="uam-clown__face" role="img" aria-label="Payaso">🤡</span>
    <h2 id="uam-clown-title">¡Sorpresa!</h2>
    <button type="button" class="btn" onclick="document.getElementById('uam-clown').close()">Cerrar</button>
</dialog>

<script>
    let uamPhotoClicks = 0;
    const uamClown = document.getElementById("uam-clown");

    document.addEventListener("click", (event) => {
        if (!(event.target instanceof Element) || !event.target.closest("[data-uam-photo]")) {
            return;
        }

        uamPhotoClicks += 1;
        if (uamPhotoClicks === 10) {
            uamClown.showModal();
        }
    });
</script>