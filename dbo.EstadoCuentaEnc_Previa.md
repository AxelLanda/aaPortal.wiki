USE [DIGIENT]
GO
/****** Object:  StoredProcedure [dbo].[EstadoCuentaEnc_Previa]    Script Date: 14/09/2018 05:19:35 p.m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
ALTER PROCEDURE [dbo].[EstadoCuentaEnc_Previa] 
  @Pd_fechaCorte  DATE
AS
/*************************************************************
 DESCRIPCION: Procedimiento para generar los estados de cuenta
 de tarjeta de creditos de cada corte.

 REVISIONES:
 Ver	Fecha		    Autor			    Descripcion
 ====	==========	============	==========================
 1.0	08/01/2018	mapastora	    Creacion del procedimiento   
*************************************************************/  
BEGIN
  
	DECLARE @AnclaMes numeric(6,0),
		@Ld_fechaCorte DATE,
		@Ld_fechaInicioCorte DATE,
		@Lv_ano CHAR(2),
		@Lv_mes CHAR(2),
		@Lv_empresa CHAR(2),
		@Lv_cartera CHAR(2),
		@Ln_result INT,
		@Lv_tipoReporte char(1);
  
	SET @AnclaMes = CONVERT(NUMERIC,LEFT(CONVERT(NVARCHAR,@Pd_fechaCorte,112),6));
	SET @Ld_fechaCorte = CONVERT(NVARCHAR,@Pd_fechaCorte,112);
	SET @Ld_fechaInicioCorte  = DATEADD(MONTH, DATEDIFF(MONTH, 0, @Ld_fechaCorte), 0)
	SET @Lv_ano = RIGHT(CONVERT(CHAR(4),YEAR(@Pd_fechaCorte)),2)
	SET @Lv_mes = RIGHT('00' + LTRIM(RTRIM(CONVERT(CHAR(2),MONTH(@Pd_fechaCorte)))),2)
	SET @Lv_empresa = '06'
	SET @Lv_cartera = RIGHT('00' + LTRIM(RTRIM(CONVERT(CHAR(2),DAY(@Pd_fechaCorte)))),2)
	SET @Lv_tipoReporte = 'C';

	SELECT
		A.numusu,
		sum(A.point_total) puntosTotales
	INTO #mastercard_puntos
	FROM VASA.dbo.mastercard_puntos A
	INNER JOIN VASA..PCM10ABM_A B ON A.numusu = B.NUMUSU
	INNER JOIN DIGIENT..CAT_PLANES_PRODUCTOS_DigiEnt C ON B.PRODUCTO = C.PRODUCTO_VASA AND B.AFF_GROUP = C.AFF_GROUP
	WHERE C.PRODUCTO_DIGIENT IN ('08','18')
	GROUP BY A.numusu

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Inicio de proceso'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------
  
	TRUNCATE TABLE dbo.EstadoCuentaPrevia_Enc;
	TRUNCATE TABLE dbo.EstadoCuentaPrevia_Det;
	TRUNCATE TABLE dbo.EstadoCuentaPreviaAgrupamiento_Det;

	DELETE FROM DIGIENT.dbo.EstadoCuentaVista_Enc_fFecha
	WHERE AnclaMes = @AnclaMes and FechaCorte = @Ld_fechaCorte

	DELETE FROM DIGIENT.dbo.EstadoCuentaVista_Det
	WHERE AnclaMes = @AnclaMes and IdLiquidacion IN (SELECT IdLiquidacion FROM DIGIENT.dbo.EstadoCuentaVista_Enc where AnclaMes = @AnclaMes and FechaCorte = @Ld_fechaCorte)

	DELETE FROM DIGIENT.dbo.EstadoCuentaVista_Enc
	WHERE AnclaMes = @AnclaMes and FechaCorte = @Ld_fechaCorte
  
	SET LANGUAGE spanish;

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Inserta en EstadoCuentaPrevia_Enc'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------
   
	INSERT INTO dbo.EstadoCuentaPrevia_Enc (
		AnclaMes
		,FechaCorte
		,IdLiquidacion
		,NumeroCuenta
		,Producto
		,GrupoAfinidad
		,nombreMercadeable
		,NombreTitular
		,Correo
		,cc_Correo
		,NumeroTarjeta
		,Periodo
		,SaldoActualHNL
		,SaldoActualUSD
		,PagoMinimoHNL
		,PagoMinimoUSD
		,PagoAtrasadoHNL
		,PagoAtrasadoUSD
		,FechaMaximaPago
		,FechaMaximaPagoLetras
		,SaldoAntHNL
		,SaldoAntUSD
		,MonedaLimite
		,LimiteCompra
		,LimiteDisponible
		,MontoExtra
		,SaldoExtra
		,DisponibleExtra
		,InteresAdeudadosHNL
		,InteresAdeudadosUSD
		,InteresesDevengadosHNL
		,InteresesDevengadosUSD
		,InteresProyectadosHNL
		,InteresProyectadosUSD
		,TasaInteresHNL
		,TasaInteresUSD
		,DiasMoraHNL
		,DiasMoraUSD
		,CuotasVencidasHNL
		,CuotasVencidasUSD
		,DiasPagoDeuda
		,EstadoElectronico
		,estadoFisico
		,productoDigient
		,puntosGanadosMes
		,puntosTotales
		,ahorroAcumuladoHNL
		,ahorroAcumuladoUSD
		,ahorroAnioActualHNL
		,ahorroAnioActualUSD
		,ahorroAnioPasadoHNL
		,ahorroAnioPasadoUSD
		,ahorroAcumuladoMesHNL
		,ahorroAcumuladoMesUSD
		,numeroDocumento
		,ruta
		,dir1
		,dir2
		,dir3
		,dir4
		,dir5
		,dir6
		,dir7
		,tipoReporte
		,sucursal
		,ciudad
	)
	SELECT
		@AnclaMes
		,@Ld_fechaCorte
		,A.IdLiquidacion
		,A.NUMUSU
		,A.Producto
		,A.GrupoAfinidad
		,A.nombreMercadeable
		,A.NombreTitular
		,A.Correo
		,A.cc_correo
		,A.NumeroTarjeta
		,A.Periodo
		,A.SaldoActualHNL
		,A.SaldoActualUSD
		,A.PagoMinimoHNL
		,A.PagoMinimoUSD
		,A.PagoAtrasadoHNL
		,A.PagoAtrasadoUSD
		,A.FechaMaximaPago
		,DATENAME(dw,A.FechaMaximaPago)+', ' + RIGHT('00'+DATENAME(dd,A.FechaMaximaPago),2) + ' '+ LEFT(DATENAME(mm,A.FechaMaximaPago),3)+'. '+ DATENAME(yy,A.FechaMaximaPago) FechaMaximaPagoLetras
		,A.SaldoAntHNL
		,A.SaldoAntUSD
		,A.MonedaLimite
		,A.LimiteCompra
		,A.LimiteDisponible
		,A.MontoExtra
		,A.SaldoExtra
		,A.DisponibleExtra
		,A.InteresAdeudadosHNL
		,A.InteresAdeudadosUSD
		,A.InteresesDevengadosHNL
		,A.InteresesDevengadosUSD
		,A.InteresProyectadosHNL
		,A.InteresProyectadosUSD
		,CONVERT(NVARCHAR,A.TasaInteresHNL)+'%'
		,CONVERT(NVARCHAR,A.TasaInteresUSD)+'%'
		,CONVERT(NVARCHAR,A.DiasMoraHNL)+' Días'
		,CONVERT(NVARCHAR,A.DiasMoraUSD)+' Días'
		,CONVERT(NVARCHAR,A.CuotasVencidasHNL) + ' Cuotas'
		,CONVERT(NVARCHAR,A.CuotasVencidasUSD) + ' Cuotas'
		,CASE
			WHEN (A.PagoMinimoHNL > 0) AND (A.SaldoActualHNL > 0) AND (A.TasaInteresHNL > 0 ) AND (A.PagoMinimoHNL > A.MontoCuotasLps) THEN
				'Número de meses que tardaría en cancelar el saldo total, si en lo sucesivo no hay más consumos ni cargos por servicios, y usted cancela solamente el pago mínimo: ' + 
				convert(varchar(5), vasa.dbo.Plazo_Pago_Minimo(60,A.PagoMinimoHNL,A.TasaInteresHNL/100,A.SaldoActualHNL,A.MontoCuotasLps)) + ' Meses'
			WHEN ((A.SaldoActualHNL<=0) OR (A.SaldoActualHNL=A.PagoMinimoHNL)) THEN
				'Número de meses que tardaría en cancelar el saldo total, si en lo sucesivo no hay más consumos ni cargos por servicios, y usted cancela solamente el pago mínimo: 0 Meses'
			WHEN (A.SaldoActualHNL>0 AND A.PagoMinimoHNL=0) THEN
				'Número de meses que tardaría en cancelar el saldo total, si en lo sucesivo no hay más consumos ni cargos por servicios, y usted cancela solamente el pago mínimo: 60 Meses'
			ELSE
				'Número de meses que tardaría en cancelar el saldo total, si en lo sucesivo no hay más consumos ni cargos por servicios, y usted cancela solamente el pago mínimo: 60 Meses'
		END  DiasPagoDeuda
		--,'Número de meses que tardaría en cancelar el saldo total, si en lo sucesivo no hay más consumos ni cargos por servicios, y usted cancela solamente el pago mínimo: 60 Meses' DiasPagoDeuda
		,A.EstadoElectronico
		,A.estadoFisico
		,A.productoDigient
		,A.puntosGanadosMes
		,a.puntosTotales		
		,a.ahorroAcumuladoHNL
		,a.ahorroAcumuladoUSD
		,a.ahorroAnioActualHNL
		,a.ahorroAnioActualUSD
		,a.ahorroAnioPasadoHNL
		,a.ahorroAnioPasadoUSD
		,a.ahorroAcumuladoMesHNL
		,a.ahorroAcumuladoMesUSD
		,a.numeroDocumento
		,a.ruta
		,A.dir1
		,A.dir2
		,A.dir3
		,A.dir4
		,A.dir5
		,A.dir6
		,A.dir7
		,@Lv_tipoReporte
		,A.sucursal
		,'00'
	FROM 
		(SELECT
			A.ID IdLiquidacion
			,A.NUMUSU
			,A.DENOCTA NombreTitular
			,B.PRODUCTO Producto
			,B.AFF_GROUP GrupoAfinidad
			,I.nombreMercadeable
			,ISNULL(H.correo,'') Correo
			,ISNULL(H.cc_correo,'') cc_correo
			,CASE 
				WHEN B.PRODUCTO = 'MP0102' AND B.AFF_GROUP = '0122' THEN
					D.numtar_16
				ELSE
					D.numtar_16_e1 
			END NumeroTarjeta
			,'Período del '+ CONVERT(NVARCHAR,DATEADD(D,1,A.FECHA_CIERRE_LIQ_ANT),103) + ' al '+ CONVERT(NVARCHAR,A.FECHA_CIERRE_LIQ_ACT,103) Periodo
			,A.SALDO_ACT_MLOCAL SaldoActualHNL
			,A.SALDO_ACT_USD SaldoActualUSD
			,A.PAGO_MIN_FECHA_LIQ_LOC PagoMinimoHNL
			,A.PAGO_MIN_FECHA_LIQ_USD PagoMinimoUSD
			,ISNULL(E.PAGO_MINIMO_VENCIDO_ML,0.00) PagoAtrasadoHNL
			,ISNULL(E.PAGO_MINIMO_VENCIDO_USD,0.00) PagoAtrasadoUSD
			,A.FECHA_VTO_LIQ_ACT FechaMaximaPago
			,A.SALDO_LIQ_ANT_MLOCAL SaldoAntHNL
			,A.SALDO_LIQ_ANT_USD SaldoAntUSD
			,A.MDA_LIMCOMP MonedaLimite
			,A.LIMCOMP LimiteCompra
			,CASE WHEN A.MDA_LIMCOMP = 'L' THEN A.LIMCOMP - (A.SALDO_ACT_MLOCAL + (A.SALDO_ACT_USD * A.CAMBIO)) ELSE A.LIMCOMP - (A.SALDO_ACT_USD + (A.SALDO_ACT_MLOCAL / A.CAMBIO)) END LimiteDisponible
			,EXFIN.Monto MontoExtra
			,EXFIN.Saldo SaldoExtra
			,ISNULL(F.DISPONIBLE_EXTRA,0.00) DisponibleExtra
			,ISNULL(M.ULT_TOT_PMIN_INTFIN_ML,0.00) InteresAdeudadosHNL
			,ISNULL(M.ULT_TOT_PMIN_INTFIN_USD,0.00) InteresAdeudadosUSD
			,0.00 InteresesDevengadosHNL
			,0.00 InteresesDevengadosUSD
			,0.00 InteresProyectadosHNL
			,0.00 InteresProyectadosUSD
			,A.tna_int_financ_cons_mlocal TasaInteresHNL
			,A.TNA_INT_FINANC_CONS_USD TasaInteresUSD
			,ISNULL(G.TRAMO_MORA_ULT_LIQ_MLOCAL ,0) DiasMoraHNL
			,ISNULL(G.TRAMO_MORA_ULT_LIQ_USD ,0) DiasMoraUSD
			,(ISNULL(G.TRAMO_MORA_ULT_LIQ_MLOCAL ,0)/30) CuotasVencidasHNL
			,(ISNULL(G.TRAMO_MORA_ULT_LIQ_USD ,0)/30) CuotasVencidasUSD
			,ISNULL((SELECT SUM(EX.MONTO_CUOTA) FROM VASA..EXTRAFIN EX WITH(NOLOCK) WHERE EXFIN.NUMUSU = EX.NUMUSU  AND A.FECHA_CORTE= EX.FECHA_CORTE and EX.MONEDA_LIQUIDAR = 340),0.00) MontoCuotasLps
			,ISNULL((SELECT SUM(EX.MONTO_CUOTA) FROM VASA..EXTRAFIN EX WITH(NOLOCK) WHERE EXFIN.NUMUSU = EX.NUMUSU  AND A.FECHA_CORTE= EX.FECHA_CORTE and EX.MONEDA_LIQUIDAR = 840),0.00) MontoCuotasUsd
			,CASE
				WHEN ((A.ESTADO = 19 AND ((A.SALDO_ACT_MLOCAL < 100 AND A.SALDO_ACT_USD <=0) OR (A.SALDO_ACT_MLOCAL <=0 AND A.SALDO_ACT_USD <=5))) OR (G.MORA_CONSOLIDADA > 90 ) OR (H.envio_electronico != 'S')) THEN
					'0'
				ELSE
					'1'
			END EstadoElectronico,
			ISNULL(H.envio_impreso,'S') estadoFisico,
			J.PRODUCTO_DIGIENT productoDigient,
			ISNULL(A.PUNTOS_ACUM_PERIODO,0) puntosGanadosMes,
			CASE
				WHEN K.puntosTotales IS NOT NULL THEN
					K.puntosTotales
				ELSE
					ISNULL(A.PUNTOS_DISPONIBLES,0)
			END puntosTotales,
			ISNULL((SELECT SUM(monto_lps)*-1 FROM vasa..DESCUENTOS_CORTE B WHERE A.NUMUSU = B.numusu AND B.fecha_corte <= @Ld_fechaCorte),0.0) ahorroAcumuladoHNL,
			ISNULL((SELECT SUM(monto_usd)*-1 FROM vasa..DESCUENTOS_CORTE B WHERE A.NUMUSU = B.numusu AND B.fecha_corte <= @Ld_fechaCorte),0.0) ahorroAcumuladoUSD,
			ISNULL((SELECT SUM(monto_lps)*-1 FROM vasa..DESCUENTOS_CORTE B WHERE A.NUMUSU = B.numusu AND YEAR(B.fecha_corte) = YEAR(@Ld_fechaCorte)),0.0) ahorroAnioActualHNL,
			ISNULL((SELECT SUM(monto_usd)*-1 FROM vasa..DESCUENTOS_CORTE B WHERE A.NUMUSU = B.numusu AND YEAR(B.fecha_corte) = YEAR(@Ld_fechaCorte)),0.0) ahorroAnioActualUSD,
			ISNULL((SELECT SUM(monto_lps)*-1 FROM vasa..DESCUENTOS_CORTE B WHERE A.NUMUSU = B.numusu AND YEAR(B.fecha_corte) = YEAR(@Ld_fechaCorte)-1),0.0) ahorroAnioPasadoHNL,
			ISNULL((SELECT SUM(monto_usd)*-1 FROM vasa..DESCUENTOS_CORTE B WHERE A.NUMUSU = B.numusu AND YEAR(B.fecha_corte) = YEAR(@Ld_fechaCorte)-1),0.0) ahorroAnioPasadoUSD,
			ISNULL((SELECT SUM(monto_lps)*-1 FROM vasa..DESCUENTOS_CORTE B WHERE A.NUMUSU = B.numusu AND (B.fecha_corte BETWEEN @Ld_fechaInicioCorte AND @Ld_fechaCorte)),0.0) ahorroAcumuladoMesHNL,
			ISNULL((SELECT SUM(monto_usd)*-1 FROM vasa..DESCUENTOS_CORTE B WHERE A.NUMUSU = B.numusu AND (B.fecha_corte BETWEEN @Ld_fechaInicioCorte AND @Ld_fechaCorte)),0.0) ahorroAcumuladoMesUSD,
			CASE
				WHEN L.secuencia IS NULL THEN
					NULL
				ELSE
					@Lv_ano + @Lv_mes + @Lv_empresa + @Lv_cartera +  L.secuencia + J.PRODUCTO_DIGIENT
			END numeroDocumento,
			ISNULL(L.ruta,'99999') ruta,
			A.DOMICILIO1_CORR dir1,
			A.DOMICILIO2_CORR dir2,
			A.DOMICILIO3_CORR dir3,
			A.PUERTA_CORR dir4,
			A.BARRIO_COMUNA_CORR dir5,
			A.CIUDAD_LOCALIDAD_CORR dir6,
			A.COD_PROV_REGION_CORR dir7,
			RIGHT('00' + LTRIM(RTRIM(A.CODCASA)),2) sucursal
	FROM (
		SELECT 
			A.NUMUSU,
			ISNULL(SUM(B.IMPORTE_ORIGINAL_MOVIMIENTO),0.00) as Monto,
			ISNULL(SUM(B.IMPORTE_ORIGINAL_MOVIMIENTO-(B.IMPORTE_LIQUIDADO_PLAN-(B.COSTO_FINANCIERO_PLAN-B.COSTO_FINANCIERO))),0.00) as Saldo  
		FROM VASA..PCMCAB01 A 
		LEFT JOIN VASA..EXTRAFIN B ON A.NUMUSU = B.NUMUSU AND A.FECHA_CORTE = B.FECHA_CORTE AND B.GROUP_MOVIMIENTO='EXF'
		WHERE A.FECHA_CIERRE_LIQ_ACT = @Ld_fechaCorte
		GROUP BY A.NUMUSU
	) EXFIN
	INNER JOIN VASA..PCMCAB01 A ON EXFIN.NUMUSU = A.NUMUSU
	INNER JOIN VASA..PCM10ABM_A B ON A.NUMUSU = B.NUMUSU
	INNER JOIN VASA..CTAS_NRO_SEC_PLASTICO C ON B.NUMUSU = C.NUMUSU
	INNER JOIN VASA..pcm03abm_a D ON C.NUMUSU = D.NUMUSU AND C.nro_sec_plastico = D.nro_sec_plastico 	
	INNER JOIN DIGIENT.dbo.CAT_PLANES_PRODUCTOS_DigiEnt J ON B.PRODUCTO = J.PRODUCTO_VASA AND B.AFF_GROUP = J.AFF_GROUP
	LEFT JOIN #mastercard_puntos K ON A.NUMUSU = K.numusu
	LEFT JOIN VASA..PCA0CART_A_DIARIO E ON A.NUMUSU = E.NUMUSU
	LEFT JOIN VASA..CUENTAS_CALIFICACIONES F ON A.NUMUSU = F.NUMUSU 
	LEFT JOIN historia..cuentas_corte G ON A.NUMUSU = G.NUMUSU AND G.FECHA_ULTIMA_LIQ = @Ld_fechaCorte AND G.MORA_CONSOLIDADA <= 90
	LEFT JOIN DIGIENT..maestro_clientes_EC H ON A.NUMUSU = H.numusu
	LEFT JOIN DIGIENT..PlanesEstadoCuenta I ON B.PRODUCTO = I.idProducto AND B.AFF_GROUP = I.idGrupoAfinidad AND I.estado = 1
	LEFT JOIN DIGIENT.dbo.TDigiEnt_CICLO L ON RIGHT('0000000000' + LTRIM(RTRIM(CONVERT(CHAR(10),A.NUMUSU))),10) = L.numusu AND L.ciclo = @Lv_cartera
	LEFT JOIN VASA.dbo.PRE_4FILE M	ON	A.NUMUSU = M.NUMUSU AND A.FECHA_CIERRE_LIQ_ACT = M.ULT_LIQ_FCIE
	WHERE A.FECHA_CIERRE_LIQ_ACT = @Ld_fechaCorte
	AND A.AFF_GROUP NOT IN('0003','0004','0006','0009','0050','0051','0052','0053')
	AND A.ESTADO IN (10,19)
	AND A.MODELO NOT IN(600,700,800,900) 
	AND A.NUMUSU NOT IN(3923032,1639155)) A

	IF (SELECT COUNT(*) FROM dbo.EstadoCuentaPrevia_Enc) = 0
	BEGIN
		PRINT 'NO HAY REGISTROS PARA ESTE CICLO'
		RETURN (0)
	END 

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Ejecutar SP_Unificar_Direcciones_EstadosDeCuentas_v2'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	UPDATE dbo.EstadoCuentaPrevia_Enc
	SET ciudad = B.CIUDAD		
	FROM dbo.EstadoCuentaPrevia_Enc A, dbo.CAT_REGIONES_CIUDAD_DigiEnt B
	WHERE A.dir7 = B.REGION 

	EXEC [dbo].[SP_Unificar_Direcciones_EstadosDeCuentas_v2] @Ld_fechaCorte, @Ln_result OUTPUT;

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Termino SP_Unificar_Direcciones_EstadosDeCuentas_v2'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	IF @Ln_result = 1
	BEGIN
		RETURN (0)
	END

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Ejecutar Actualizar_Ruta_EstadoCuentaEnc'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	EXEC [dbo].[Actualizar_Ruta_EstadoCuentaEnc] @Lv_cartera,@Lv_ano,@Lv_mes,@Lv_empresa, @Ln_result OUTPUT;

	IF @Ln_result = 1
	BEGIN
		RETURN (0)
	END
    
	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Inserta en EstadoCuentaPrevia_Det'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------
    
	INSERT INTO dbo.EstadoCuentaPrevia_Det (
		AnclaMes
		,IdLiquidacion
		,NumeroCuenta
		,MovFecha
		,MovHora
		,CutRelacionado
		,MovGrupo
		,CodigoOperacion
		,MovDescripcion
		,Comprobante
		,MontoHNL
		,MontoUSD
		,idTipo
		,nombreAgrupamiento
		,nombreAgrupamientoMov
		,orden
		,tipoReporte
	) 
	SELECT
		@AnclaMes
		,DET.IDF
		,DET.NumeroCuenta
		,DET.MovFecha
		,DET.MovHora
		,DET.CutRelacionado
		,DET.MovGrupo
		,CASE
			WHEN DET.CodigoOperacion = '991152' THEN
				'991052'
			ELSE
				DET.CodigoOperacion
		END CodigoOperacion
		,CASE
			WHEN DET.MovGrupo = 'AJD' AND DET.CodigoOperacion = '800013' THEN
				RIGHT(DETL04.REF04,38) + ' 2015'
			WHEN DET.CodigoOperacion = '991152' THEN
				'INTERESES FINANCIACION'
			WHEN DETL01.REF01 IS NOT NULL THEN
				DETL01.REF01	
			WHEN DETL02.REF02 IS NOT NULL THEN
				DETL02.REF02
			WHEN DETL03.REF03 IS NOT NULL THEN
				DETL03.REF03
			WHEN DETL04.REF04 IS NOT NULL THEN
				RIGHT(DETL04.REF04,38)
			ELSE
				''	 
			END MovDescripcion
		,ISNULL(DETL02.NUM_COMP,'') Comprobante
		,ISNULL(DETL01.IMP_MLOCAL,ISNULL(DETL02.IMP_MLOCAL,ISNULL(DETL03.IMP_MLOCAL,ISNULL(DETL04.IMP_MLOCAL,0.00)))) MontoHNL
		,ISNULL(DETL01.IMP_USD, ISNULL(DETL02.IMP_USD,ISNULL(DETL03.IMP_USD,ISNULL(DETL04.IMP_USD,0.00)))) MontoUSD
		,OperAgrup.idTipo
		,tipoAgrup.signo+' '+tipoAgrup.nombre nombreAgrupamiento
		,CASE
			WHEN OperAgrup.idTipo = 4 THEN
				CASE
					WHEN DET.grupoAfinidad = '0122' THEN
						tipoAgrup.signo+' PRÉSTAMO NO. '+det.NombreTitular+' '+tipoAgrup.nombre+' '+det.nombreTarjeta
					WHEN det.nombreTarjeta IS NULL THEN
						tipoAgrup.signo+' '+tipoAgrup.nombre
					ELSE
						tipoAgrup.signo+' TARJETA '+det.numeroTarjeta+' '+tipoAgrup.nombre+' '+det.nombreTarjeta
				END
			ELSE
				tipoAgrup.signo+' '+tipoAgrup.nombre 
		END nombreAgrupamientoMov
		,tipoAgrup.orden
		,@Lv_tipoReporte
	FROM (
		SELECT 
			DET.ID,
			DET.IDF,
			DET.IDK,
			DET.NUMUSU NumeroCuenta,   
			DET.MOV_FECHA MovFecha,  
			RIGHT('00' + RTRIM(LTRIM(CONVERT(CHAR(2),DET.TRAN_HORA))),2) + ':' + RIGHT('00' + RTRIM(LTRIM(CONVERT(CHAR(2),DET.TRAN_MIN))),2) MovHora,
			CASE
				WHEN DET.CUT_RELACIONADO IS NULL THEN
					DET.CUT
				ELSE
					DET.CUT_RELACIONADO
			END CutRelacionado,    
			DET.MARCA_MOV_LOCAL MarcaMovLocal,
			DET.NRO_REGISTRO NumeroRegistro,
			DET.COD_PAIS_ORIGEN CodigoPaisOrigen,
			DET.MOV_GRUPO MovGrupo,
			DET.CODOPERACION CodigoOperacion,
			CONVERT(VARCHAR(10), @Ld_fechaCorte, 120) FechaCorte,
			c.nombreTitular,
			vasa.dbo.TarjetaMask(substring(det.NUMTAR,1,16),'X',6,6) numeroTarjeta,
			RIGHT(b.APYNOMTAR,LEN(b.APYNOMTAR)-CHARINDEX ('/',b.APYNOMTAR,1)) + ' ' + LEFT(b.APYNOMTAR,CHARINDEX ('/',b.APYNOMTAR,1)-1) nombreTarjeta,
			DET.AFF_GROUP grupoAfinidad
		FROM VASA..PCMDET01  DET WITH(NOLOCK)
		LEFT JOIN VASA..PCM03ABM_A B WITH(NOLOCK) ON DET.NUMUSU = B.NUMUSU AND DET.NUMTAR = B.numtar_16
		INNER JOIN DIGIENT.dbo.EstadoCuentaPrevia_Enc C ON DET.NUMUSU = C.NumeroCuenta AND FechaCorte = @Ld_fechaCorte
		WHERE DET.IDF IN (select DISTINCT IdLiquidacion from DIGIENT.dbo.EstadoCuentaPrevia_Enc WHERE FechaCorte = @Ld_fechaCorte)
		AND DET.NUMUSU IN (select NumeroCuenta from DIGIENT.dbo.EstadoCuentaPrevia_Enc WHERE FechaCorte = @Ld_fechaCorte)
	) DET
	LEFT JOIN DIGIENT.dbo.OperacionesAgrupamientoEstadoCuenta OperAgrup ON DET.CodigoOperacion = OperAgrup.codigoOperacion
	LEFT JOIN DIGIENT.dbo.TiposAgrupamientoEstadoCuenta tipoAgrup ON OperAgrup.idTipo = tipoAgrup.idTipo AND tipoAgrup.estado = 1
	LEFT JOIN VASA..PCMDET01_L01 DETL01 ON DET.ID = DETL01.ID AND DET.IDF = DETL01.IDF AND DET.IDK = DETL01.IDK --Pagod
	LEFT JOIN VASA..PCMDET01_L02 DETL02 ON DET.ID = DETL02.ID AND DET.IDF = DETL02.IDF AND DET.IDK = DETL02.IDK --Compras
	LEFT JOIN VASA..PCMDET01_L03 DETL03 ON DET.ID = DETL03.ID AND DET.IDF = DETL03.IDF AND DET.IDK = DETL03.IDK --Totales Subgrupo Tarjeta
	LEFT JOIN VASA..PCMDET01_L04 DETL04 ON DET.ID = DETL04.ID AND DET.IDF = DETL04.IDF AND DET.IDK = DETL04.IDK --TotalIntereses
	WHERE DET.NumeroRegistro NOT IN(3,10,19)

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Actualizar Intereses'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------
	CREATE TABLE #SUM_INTERESES(
		NUMUSU INT, 
		MONTO_TRANS_L MONEY,
		MONTO_TRANS_D MONEY
	)
	--------------------------------------------------------------
	INSERT INTO #SUM_INTERESES
	SELECT NumeroCuenta, 0, 0 FROM dbo.EstadoCuentaPrevia_Enc								
	--------------------------------------------------------------
	SELECT NumeroCuenta, SUM(MontoHNL) MONTO_TRANS_L, SUM(MontoUSD)  MONTO_TRANS_D
	INTO #SUM_INTERESES2
	FROM dbo.EstadoCuentaPrevia_Det
	WHERE MovGrupo IN ('AJD','CGO','RPA')
	AND CodigoOperacion IN ( '000503','090067','250018','250019','250028','250029','800011','800012','991052','991050','991152')
	AND MovDescripcion LIKE '%INTERES%'	
	GROUP BY NumeroCuenta
	--------------------------------------------------------------
	UPDATE #SUM_INTERESES
	SET MONTO_TRANS_L = W.MONTO_TRANS_L, MONTO_TRANS_D = W.MONTO_TRANS_D
	FROM #SUM_INTERESES V, #SUM_INTERESES2 W
	WHERE V.NUMUSU = W.NumeroCuenta
	--------------------------------------------------------------
	UPDATE dbo.EstadoCuentaPrevia_Enc
	SET InteresesDevengadosHNL = W.MONTO_TRANS_L, 
	InteresesDevengadosUSD = W.MONTO_TRANS_D 
	FROM dbo.EstadoCuentaPrevia_Enc V, #SUM_INTERESES W
	WHERE V.NumeroCuenta = W.NUMUSU

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Agregar a EstadoCuentaPreviaAgrupamiento_Det'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	INSERT INTO dbo.EstadoCuentaPreviaAgrupamiento_Det(
		NumeroCuenta
		,TotalPagosMontoHNL
		,TotalPagosMontoUSD
		,TotalAhorroMontoHNL
		,TotalAhorroMontoUSD
		,TotalFinanciamientoMontoHNL
		,TotalFinanciamientoMontoUSD
		,TotalComprasMontoHNL
		,TotalComprasMontoUSD
		,TotalCargosMontoHNL
		,TotalCargosMontoUSD
	)
	SELECT
		NumeroCuenta
		,ISNULL((SELECT SUM(MontoHNL) FROM dbo.EstadoCuentaPrevia_Det B WHERE A.NumeroCuenta = b.NumeroCuenta AND B.orden = 1),0.0)
		,ISNULL((SELECT SUM(MontoUSD) FROM dbo.EstadoCuentaPrevia_Det B WHERE A.NumeroCuenta = b.NumeroCuenta AND B.orden = 1),0.0)
		,ISNULL((SELECT SUM(MontoHNL) FROM dbo.EstadoCuentaPrevia_Det B WHERE A.NumeroCuenta = b.NumeroCuenta AND B.orden = 2),0.0)
		,ISNULL((SELECT SUM(MontoUSD) FROM dbo.EstadoCuentaPrevia_Det B WHERE A.NumeroCuenta = b.NumeroCuenta AND B.orden = 2),0.0)
		,ISNULL((SELECT SUM(MontoHNL) FROM dbo.EstadoCuentaPrevia_Det B WHERE A.NumeroCuenta = b.NumeroCuenta AND B.orden = 3),0.0)
		,ISNULL((SELECT SUM(MontoUSD) FROM dbo.EstadoCuentaPrevia_Det B WHERE A.NumeroCuenta = b.NumeroCuenta AND B.orden = 3),0.0)
		,ISNULL((SELECT SUM(MontoHNL) FROM dbo.EstadoCuentaPrevia_Det B WHERE A.NumeroCuenta = b.NumeroCuenta AND B.orden = 4),0.0)
		,ISNULL((SELECT SUM(MontoUSD) FROM dbo.EstadoCuentaPrevia_Det B WHERE A.NumeroCuenta = b.NumeroCuenta AND B.orden = 4),0.0)
		,ISNULL((SELECT SUM(MontoHNL) FROM dbo.EstadoCuentaPrevia_Det B WHERE A.NumeroCuenta = b.NumeroCuenta AND B.orden = 5),0.0)
		,ISNULL((SELECT SUM(MontoUSD) FROM dbo.EstadoCuentaPrevia_Det B WHERE A.NumeroCuenta = b.NumeroCuenta AND B.orden = 5),0.0)
	FROM dbo.EstadoCuentaPrevia_Enc A

	UPDATE dbo.EstadoCuentaPrevia_Enc
	SET InteresProyectadosHNL = CASE 
									WHEN (A.SaldoActualHNL-B.TotalFinanciamientoMontoHNL-B.TotalCargosMontoHNL) * ((CONVERT(MONEY,REPLACE(A.TasaInteresHNL,'%',''))/100)/12) <=0 THEN
										0.00
									ELSE
										(A.SaldoActualHNL-B.TotalFinanciamientoMontoHNL-B.TotalCargosMontoHNL) * ((CONVERT(MONEY,REPLACE(A.TasaInteresHNL,'%',''))/100)/12)
								END,
	InteresProyectadosUSD = CASE 
								WHEN (A.SaldoActualUSD-B.TotalFinanciamientoMontoUSD-B.TotalCargosMontoUSD) * ((CONVERT(MONEY,REPLACE(A.TasaInteresUSD,'%',''))/100)/12) <=0 THEN
									0.00
								ELSE
									(A.SaldoActualUSD-B.TotalFinanciamientoMontoUSD-B.TotalCargosMontoUSD) * ((CONVERT(MONEY,REPLACE(A.TasaInteresUSD,'%',''))/100)/12)
							END
	FROM dbo.EstadoCuentaPrevia_Enc A
	INNER JOIN dbo.EstadoCuentaPreviaAgrupamiento_Det B ON A.NumeroCuenta = B.NumeroCuenta

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Eliminar EstadoCuentaPrevia_Enc sin EstadoCuentaPrevia_Det'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	DELETE FROM dbo.EstadoCuentaPrevia_Enc
	WHERE NumeroCuenta NOT IN (SELECT NumeroCuenta FROM dbo.EstadoCuentaPrevia_Det WHERE AnclaMes = @AnclaMes)

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Agrupar intereses EstadoCuentaPrevia_Det'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	select NumeroCuenta, MovGrupo, CodigoOperacion, MovDescripcion, sum(MontoHNL) MontoHNL, sum(MontoUSD) MontoUSD 
	into #intereses_fin_antic
	from dbo.EstadoCuentaPrevia_Det
	where MovGrupo = 'CGO'
	AND CodigoOperacion ='991052'
	group by  NumeroCuenta, MovGrupo, CodigoOperacion, MovDescripcion
	order by NumeroCuenta
	
	--------------------------------------------------------------------------------------------
	
	update dbo.EstadoCuentaPrevia_Det
	set MontoHNL = w.MontoHNL, MontoUSD = w.MontoUSD
	from dbo.EstadoCuentaPrevia_Det v, #intereses_fin_antic w
	where v.NumeroCuenta = w.NumeroCuenta
	and v.MovGrupo = w.MovGrupo
	and v.CodigoOperacion = w.CodigoOperacion ;
	
	------------------------------------------------------------------------------------------
	
	WITH det
	AS (
		SELECT 
			*,
			ROW_NUMBER () 
			OVER(PARTITION BY NumeroCuenta,MovGrupo,CodigoOperacion 
			ORDER BY NumeroCuenta,MovGrupo,CodigoOperacion DESC) AS RowN  
		FROM dbo.EstadoCuentaPrevia_Det 
		WHERE MovGrupo = 'CGO'
		AND CodigoOperacion ='991052'
	)
	UPDATE det
	SET fila = RowN	

	DELETE  dbo.EstadoCuentaPrevia_Det
	WHERE fila > 1

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaEnc_Previa'
	,'EstadoCuentaEnc_Previa'
	,'Actualizar CUT EstadoCuentaPrevia_Det'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	-------Actualización de CUT de LARACH----------------------------
	SELECT NumeroCuenta, MIN(MovFecha) AS MovFecha, '                    ' AS CutRelacionado
	INTO #CON_LARACH
	from dbo.EstadoCuentaPrevia_Det 
	where MovGrupo = 'CON'
	AND MovDescripcion LIKE '%LARACH%'
	GROUP BY NumeroCuenta
	
	UPDATE #CON_LARACH
	SET CutRelacionado = ltrim(rtrim(isnull(w.CutRelacionado,'')))
	FROM #CON_LARACH v,  dbo.EstadoCuentaPrevia_Det w
	where v.NumeroCuenta = w.NumeroCuenta
	and convert(varchar(12), v.MovFecha, 120) = convert(varchar(12), w.MovFecha, 120)
	and w.MovGrupo = 'CON'
	AND w.MovDescripcion LIKE '%LARACH%'

	UPDATE dbo.EstadoCuentaPrevia_Det
	SET CutRelacionado = w.CutRelacionado
	from dbo.EstadoCuentaPrevia_Det v, #CON_LARACH w
	where v.NumeroCuenta = w.NumeroCuenta
	and v.MovGrupo = 'BON'
	AND v.MovDescripcion LIKE '%LARACH%'
	-------------------------------------------------------------------------

	-------Actualización de CUT de UNO----------------------------
	SELECT NumeroCuenta, MIN(MovFecha) AS MovFecha, '                    ' AS CutRelacionado
	INTO #CON_UNO
	from dbo.EstadoCuentaPrevia_Det 
	where MovGrupo = 'CON'
	AND MovDescripcion LIKE '%UNO%'
	GROUP BY NumeroCuenta

	UPDATE #CON_UNO
	SET CutRelacionado = ltrim(rtrim(isnull(w.CutRelacionado, '')))
	FROM #CON_UNO v,  dbo.EstadoCuentaPrevia_Det w
	where v.NumeroCuenta = w.NumeroCuenta
	and convert(varchar(12), v.MovFecha, 120) = convert(varchar(12), w.MovFecha, 120)
	and w.MovGrupo = 'CON'
	AND w.MovDescripcion LIKE '%UNO%'
	
	UPDATE dbo.EstadoCuentaPrevia_Det
	SET CutRelacionado = w.CutRelacionado
	from dbo.EstadoCuentaPrevia_Det v, #CON_UNO w
	where v.NumeroCuenta = w.NumeroCuenta
	and v.MovGrupo = 'BON'
	AND v.MovDescripcion LIKE '%UNO%'
	---------------------------------------------------------------------------
	
	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Calcular CAT EstadoCuentaPrevia_Det'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	-------------------Calculo de CAT-------------------
	SELECT    
		ROUND((POWER((CONVERT(FLOAT,vasa.dbo.Funcion_IRR((CAST(CUOTAS_PLAN as float)- CAST(CUOTA_NRO as float))+1,cast(MONTO_CUOTA as float),CAPITAL_PENDIENTE_LIQUIDAR*-1,0)) / CONVERT(FLOAT,100)) + CONVERT(FLOAT,1),12) - 1) * 100,2) CAT
		,NUMUSU
		,CUT
		,CUT_RELACIONADO
	INTO #TEMPORAL
	FROM VASA..EXTRAFIN a
	WHERE a.id IN (SELECT ID FROM VASA..ARCHIVO_RECIBIDAS 
				WHERE NOMBRE_ARCHIVO LIKE '730CUO_PEND_%'
				AND ESTADO_ARCHIVO='A'
				AND CONVERT(CHAR(10),FECHA_GENERACION,120)=CONVERT(CHAR(10),GETDATE(),120) )
	and a.TASA_COSTO_FINANCIERO <> 0
	and a.cuota_nro>0

	UPDATE dbo.EstadoCuentaPrevia_Det
	SET Cat= CONVERT(NVARCHAR,B.CAT) + '%'
	FROM dbo.EstadoCuentaPrevia_Det  A
	INNER JOIN #TEMPORAL B ON (A.CutRelacionado=B.CUT)
	WHERE MovGrupo IN ('INT','EXF')

	SELECT    ROUND((POWER((CONVERT(FLOAT,vasa.dbo.Funcion_IRR(CAST(CUOTAS_PLAN as float),cast(MONTO_CUOTA as float),((cast(IMPORTE_ORIGINAL_MOVIMIENTO as float)*0.025) - cast(IMPORTE_ORIGINAL_MOVIMIENTO as float)),0)) / CONVERT(FLOAT,100)) + CONVERT(FLOAT,1),12) - 1) * 100,2) CAT
	,NUMUSU
	,CUT
	,CUT_RELACIONADO
	INTO #TEMPORAL2
	FROM VASA..EXTRAFIN a
	WHERE a.id IN (SELECT ID FROM VASA..ARCHIVO_RECIBIDAS 
					WHERE NOMBRE_ARCHIVO LIKE '730CUO_PEND_%'
					AND ESTADO_ARCHIVO='A'
					AND CONVERT(CHAR(10),FECHA_GENERACION,120)=CONVERT(CHAR(10),GETDATE(),120) )
	and a.TASA_COSTO_FINANCIERO <> 0
	and a.cuota_nro=0

	UPDATE dbo.EstadoCuentaPrevia_Det
	SET Cat= CONVERT(NVARCHAR,B.CAT) + '%'
	FROM dbo.EstadoCuentaPrevia_Det  A
	INNER JOIN #TEMPORAL2 B ON (A.CutRelacionado=B.CUT)
	WHERE MovGrupo IN ('INT','EXF')
	
	---------------------------------------------------------------							
	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Ejecutar procedimiento EstadoCuentaEnc_Vista'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------
	
	EXEC [dbo].[EstadoCuentaEnc_Vista]  @Ld_fechaCorte, @Ln_result OUTPUT; 

	IF @Ln_result = 1
	BEGIN
		RETURN (0)
	END

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Ejecutar procedimiento GeneracionCorreoEstadoCuenta'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	EXEC [dbo].[GeneracionCorreoEstadoCuenta] @Ld_fechaCorte, @Ln_result OUTPUT; 

	IF @Ln_result = 1
	BEGIN
		RETURN (0)
	END 

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Ejecutar procedimiento GeneracionControlSubscripcionesEstadoCuenta'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	EXEC [dbo].[GeneracionControlSubscripcionesEstadoCuenta] @Ld_fechaCorte, @Ln_result OUTPUT; 

	IF @Ln_result = 1
	BEGIN
		RETURN (0)
	END 
	
	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Ejecutar procedimiento GENERA_VALIDACIONES_EC_CICLICAS'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	--exec dbo.GENERA_VALIDACIONES_EC_CICLICAS @Ld_fechaCorte

	DROP TABLE #SUM_INTERESES;
	DROP TABLE #SUM_INTERESES2;
	DROP TABLE #mastercard_puntos;
	DROP TABLE #intereses_fin_antic;
	DROP TABLE #CON_LARACH;
	DROP TABLE #CON_UNO;
	DROP TABLE #TEMPORAL;
	DROP TABLE #TEMPORAL2;
	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Termino proceso EstadoCuentaEnc_Previa'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------   
  
END;